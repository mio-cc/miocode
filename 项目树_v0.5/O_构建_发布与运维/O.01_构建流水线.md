# O.01 构建流水线

| 项 | 内容 |
|---|---|
| 编号 | O.01 |
| 类型 | 实施 |
| 上级 | O 构建、发布与运维 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 引01 §4（Makefile）；`G.15`；`G.16`；`B.02` §4–§5；`P.09` K186–K188、K472 |
| 最后修改 | 2026-12-11 |

## 1. 职责
仓库根的 `Makefile`、`Taskfile.yaml` 和三个工具 `tools/build`、`tools/dev`、`tools/relay`（代码接力，`G.02.06`）：提供 `gen`、`dev`、`build`、`test`、`lint`、`check`、`e2e`、`clean` 八个目标；把前端生产构建放进 `cmd/anydoor/dist/`；构建 `anydoor`、`anydoorctl` 并注入版本信息。

## 2. 不做什么
| 不做 | 归谁 |
|---|---|
| 生成器内部（schema → Go / TS、令牌、图标、文案、字体） | `G.16`、`C.14` 及各生成物的叶子；本节点只调用 `go run ./tools/gen` |
| CI 上怎么编排、哪些必过 | `O.02` |
| 六个平台交叉编译、归档、校验和 | `O.03`（调用本节点的 `tools/build`） |
| `anydoor` 的开发模式代理、嵌入资源的服务方式 | `B.02` |
| 各类测试的内容 | `Q`、`W.12` |

## 3. 继承的上级约束
`O-R1`–`R5`；`G.15`（全部）；`G.16` §1、清单；`G.09-R2`；`G.07-R7`；`G.03-R1`、`R6`（按 K188 修改后）；`B.02` §4（`embed.go`）、§5（按 K187 修改后）；`W.11` §4.2（性能构建不进程序）；`S.12-R6`。

## 4. 接口

### 4.1 目标
| 目标 | 做什么 | 底层命令（Windows 上直接执行这一列即可） |
|---|---|---|
| `gen` | 重新生成全部生成物 | `go run ./tools/gen`（不带子命令 = 全部：schema 类型与常量、数据表、`wire.ts`、令牌与主题、图标、文案、字体；字体输入的哈希没变时跳过子集化） |
| `dev` | 开发模式：后端 + 前端，一个终端里同时运行 | `go run ./tools/dev` |
| `build` | 生产构建：前端 → 嵌入 → `bin/anydoor`、`bin/anydoorctl` | `pnpm -C web build` 然后 `go run ./tools/build` |
| `test` | Go 与前端单元测试 | `go test ./... -count=1` 然后 `pnpm -C web test` |
| `lint` | 全部静态检查 | `golangci-lint run ./...`、`go run ./tools/depcheck`、`go run ./tools/lint/quirkscheck`、`go run ./tools/lint/typenamecheck`、`pnpm -C web lint` |
| `check` | 提交前的完整检查，与 CI 必过部分一致（不含端到端和性能） | `go run ./tools/build -check`：依次执行 `gen` → 生成物与工作区无差异 → `lint` → `test` |
| `e2e` | 端到端与视觉回归 | `build` 然后 `pnpm -C web test:e2e`、`pnpm -C web test:visual`（`W.12`） |
| `clean` | 删除输出目录 | `go run ./tools/build -clean`：删除 `bin/`、`dist/`、`web/dist/`、`web/dist-perf/`、`web/.perf/`、`web/.test/`，并把 `cmd/anydoor/dist/` 恢复成只有占位文件 |

`Makefile` 与 `Taskfile.yaml` 各自声明这八个目标，每个目标只有一行，调用上表最后一列；两者的目标列表必须完全相同（`tools/build` 的测试检查）。

### 4.2 `tools/build`
```
go run ./tools/build [-os GOOS] [-arch GOARCH] [-out DIR] [-preview] [-check] [-clean]
```
- 缺省 `-os`、`-arch` 为本机，`-out` 为 `bin/`。
- 步骤：① 检查 `web/dist/index.html` 存在（不存在则提示先运行 `pnpm -C web build` 并退出 1）；② 清空 `cmd/anydoor/dist/`（保留占位文件 `.gitkeep`），把 `web/dist/` 整个复制进去；③ 以 `CGO_ENABLED=0`、`-trimpath`、`-ldflags "-s -w -X main.version=… -X main.commit=… -X main.date=…"` 构建 `./cmd/anydoor` 与 `./cmd/anydoorctl`，Windows 目标加 `.exe`。
- 版本信息（`G.09-R2`、`B.02` §5 `--version`）：
  | 变量 | 取值 |
  |---|---|
  | `main.version` | 最近的 `v*` 标签去掉 `v`（`git describe --tags --match 'v*'`）；当前提交不在标签上时加 `-dev.<距离>`；工作区有未提交修改时再加 `+dirty`；仓库里还没有标签时为 `0.0.0-dev`。`-preview` 时在主版本号后加 `-preview`（`O-R6`） |
  | `main.commit` | 当前提交的完整哈希 |
  | `main.date` | 当前提交的提交时间（UTC，RFC 3339），不是当前时间（`O-R3`，`P.09` K186） |
- `tools/build` 只用 Go 标准库和 `os/exec` 调 `go`、`git`；不依赖 `make`、shell、`cp`。

### 4.3 `tools/dev`
- 同时启动 `go run ./cmd/anydoor --dev --data-dir ./.anydoor-dev --fake-llm=<按参数>` 和 `pnpm -C web dev`，把两边的输出加前缀 `[api]`、`[web]` 合并打印；任一进程退出或收到 Ctrl+C 时结束另一个（Windows 上用 `CTRL_BREAK_EVENT`，其他平台用 `SIGINT`）。
- 参数原样转给 `anydoor`（例如 `go run ./tools/dev -- --fake-llm`）。

### 4.4 依赖
Go 标准库；本机已装的 `go`、`git`、`node`、`pnpm`（版本按 `O-R2`）；`go run ./tools/gen`（`G.16`）；`cmd/anydoor/embed.go`（`B.02`）。

### 4.5 `tools/relay`（代码接力工具，`G.02.06`）
```
go run ./tools/relay status                 本仓库的接力状态
go run ./tools/relay next                   可以领取的叶子
go run ./tools/relay start <叶子> [--resume] [--slice <片名>] 领取（或接着做）一个叶子，生成任务包
go run ./tools/relay adopt <叶子> --supersede <claim-id> [--name 简称] [--slice <片名>] 受控接续历史领取
go run ./tools/relay check <叶子>           交付前、接手时的检查（G.02.06-R14）
go run ./tools/relay diff <叶子>            依据文档在领取后改了哪些
go run ./tools/relay stale [--accept <叶子>] 冻结后依据文档又被改过的叶子；复查后确认代码不用改
go run ./tools/relay slice <片名> [--no-build] 整片验证（G.02.06-R23）
```
- **读设计文档**：位置按 `G.02.06-R1`（`ANYDOOR_DOCS`，缺省 `../sj/项目树_v0.5`）；读 `树索引.json`、各文档文件头（状态）、实施卡的"要建 / 要改的文件""不许碰的文件""测试用例"三行。设计仓库的提交号用 `git -C <文档目录> rev-parse HEAD` 取；文档目录有未提交的修改时 `start` 拒绝领取（依据必须是已提交的版本）。
- **领取记录的历史语义（R21）**：每条新记录写稳定的 `claim_id`；由旧版本工具写出的没有 `claim_id` 的记录按 `legacy:<sha256>` 计算稳定 ID，哈希输入只含 `leaf、branch、claimed_by、claimed_at、docs_commit、slice、base`，不含状态、`head`、桩或依据正文。新记录的 `claim_id` 为 `claim:<sha256>`，并可写一个 `supersedes` 指向同一叶子的旧 ID。工具从工作区、本地分支和远端分支收集记录，按 ID 合并同一记录的状态修订；同一 ID 对应不同叶子、身份字段或 `supersedes` 时拒绝，不能靠状态优先级掩盖冲突。
- **统一解析**：`status`、`start`、`check`、`slice`、`stale` 都先用同一个关系解析器校验 claim 图。`supersedes` 的目标不存在、属于另一叶子、形成环、同一 ID 的内容冲突，或同一叶子出现多个没有被后继 claim 接走的当前 tip，均拒绝并指出叶子和 ID；被后继 claim 接走的旧记录只作历史，不阻塞领取、白名单或检查。状态（`claimed` / `delivered` / `merged`）只描述该 ID 的交付阶段，不决定当前 tip。
- **`adopt`**：用于冻结叶子重开或旧工具记录迁移。`relay adopt <叶子> --supersede <claim-id>` 必须指定现有、同叶子的历史 ID；工作区已有该叶子的未完成 claim 时，只在其身份字段不冲突的前提下补写 `claim_id` 和 `supersedes`；没有未完成 claim 时按普通 `start` 建新分支和记录，并把新记录显式接到目标 ID。命令不改历史记录、不删 refs、不伪造状态或交付；写完后用同一解析器确认只剩一个当前 tip，再提交领取记录和 `RELAY.md`。
- **`status`**：列出 ① 已领取未合并的叶子：分支、领取人、最后一次提交、工作区有没有未提交的改动；② 每个已领取叶子的测试用例编号覆盖（实施卡里的编号 ÷ 已出现在测试名开头的编号）；③ 全部桩（扫描 `// STUB(` 开头的文件）；④ `docs/relay/*.review.md` 里没处理完的评审意见：评审记录是一张表头里有"结论"一列的表，结论一格以"不符合"或"有疑问"开头、而且这一行没有写"已处理"的才算；表头和说明文字不算（`G.02.06-R18`，`P.09` K199）。
- **`next`**：按树的顺序列出状态为"已审"、还没有被领取的实施叶子。
- **`start --resume --accept-docs`**：依据文档在领取后改过时，实施者先用 `diff` 读改动、确认代码怎么处理并记进 `RELAY.md` 本棒记录，再用这个选项把 `docs/relay/<叶子>.json` 的依据更新为当前的设计文档（`G.02.06-R13`）。不读改动就更新依据，等于跳过第 ⑥ 项，评审时退回。
- **`start`**：按 `G.02.06-R4`–`R7` 检查，然后：建分支；写 `docs/relay/<叶子>.json`（§5）；在 `RELAY.md` 最上面插入一条领取记录（模板见 `RELAY.md` 顶部）；按 `G.02.01` §3、`G.02.02`（必读集合、一层引用、按任务类型的附加集合、不附的东西）拼出任务包 `.relay/tasks/<叶子>.md`，文档按原文附上（`G.02.01-R4`）。`--resume`：只重新生成任务包，不建分支、不改领取记录。已有历史 claim 的叶子不能用普通 `start` 无链接重开，必须用 `adopt` 明确 supersede 目标。`--slice <片名>`（`G.02.06-R23`，片名只用小写字母、数字和连字符）：分支用 `slice/<片名>`，已有就切过去，没有就从 `main` 建；领取前对这一片里还在做的叶子跑 ①–⑥（不跑 ⑦），有不通过的就打印结果、拒绝领取，全部通过就把它们标为 `delivered` 并写上 `head`（当前提交），和新叶子的领取记录一起提交；新叶子的 `base` 是领取前的提交；同一片的叶子不做白名单重叠检查（在同一个分支上依次做）。
- **`check`**：第 ③ 项的依赖清单读 `tools/deps/allow.txt`；它还不存在（`O.02` 之前）时直接读设计文档 `G.10` §3 各表里的包名（`P.09` K196）。按 `G.02.06-R14` 的七项逐项输出"通过 / 不通过 + 原因"；比较的起点是分支和 `main` 的分叉点；片内的叶子从领取记录的 `base` 算起，已标为 `delivered` 的只看到 `head` 为止（记录里的提交已经不存在时退回分叉点）；片内叶子的白名单另外允许同一片其他叶子的领取记录和 `docs/relay/<片名>.review.md`；① 里实施卡逐个写出的文件优先于"不许碰"里的目录（`G.02.06-R24` ④）；④ 在 Go 里看 `func Test…`、`t.Run(` 的删除和 `t.Skip(` 的新增，在前端看 `test(`、`it(` 的删除和 `.skip(`、`.only(`、`test.fixme(` 的新增；⑤ 测试用例编号的格式取实施卡里的写法（`W0601-T3`、`O01-T2`、`B0407-T5`）。第 ⑦ 项可以用 `--no-build` 跳过（只在本地快速自查时用；交付和 CI 不允许跳过）。
- **`diff`**：对 `docs/relay/<叶子>.json` 里哈希变了的文档，列出 `git -C <文档目录> diff <依据提交号> -- <文件>` 涉及的小节标题。
- **`stale`**：对状态为"冻结"的叶子，比较冻结时的依据与当前文档，列出改过的叶子和文档，并提示下一步（`G.02.06-R21`）。`stale --accept <叶子>`：复查后代码不用改时，把这个冻结叶子的依据更新为当前设计文档（规则同 `start --resume --accept-docs`：设计仓库必须已提交；只用于"冻结"的叶子；依据没变就什么也不做），提示在 `RELAY.md` 记复查结论、和领取记录一起按合并请求流程合并。`status` 里设计文档状态是"冻结"的叶子显示"已冻结"，不再列分支和测试覆盖；依据改过的加一行提示运行 `stale`（`P.09` K200）。
- **`slice <片名>`**：整片验证（`G.02.06-R23`）。代码仓库必须没有未提交的改动；对这一片的每个叶子按自己的范围输出 ①–⑥，整片跑一次 ⑦（`--no-build` 跳过，只用于本地自查）；全部通过时把还在做的叶子标为 `delivered`，提示提交它们的领取记录。`status` 里片内已完成的叶子显示"片内已完成，等整片验证与合并"（`P.09` K208）。
- 只用 Go 标准库和 `os/exec` 调 `git`（`G.10-R3`）；输出中文；退出码 0 通过、1 不通过、2 用法错误。

## 5. 数据结构
`docs/relay/<叶子>.json`（`G.02.06-R6`，提交进仓库）：
```json
{ "leaf": "O.01", "branch": "feat/O.01-build", "claimed_by": "Quick", "claimed_at": "2026-11-23T03:00:00Z",
  "docs_commit": "5d05e19…", "docs": { "G_工程规范/G.02_AI_实施者守则/G.02_AI_实施者守则.md": "sha256:…" },
  "stubs": ["cmd/anydoor/main.go"], "state": "claimed",
  "slice": "m0-contract", "base": "3f2a…", "head": "9c1d…" }
```
`docs` 里的指纹是去掉文件头"状态""最后修改"两行和"变更记录"一节之后的 SHA-256：设计方冻结一个叶子（只改状态和变更记录）不算改动，正文改了才算（`G.02.06-R13`、`R21`）。
`state` 取 `claimed`（领取）、`delivered`（检查和评审都通过，等合并；片内叶子是"片内已完成"）、`merged`（已合并，等设计方冻结）。`slice`、`base`、`head` 只出现在片内领取的叶子上（`G.02.06-R23`）：`base` 是领取前的提交，`head` 是完成时的提交。
`claim_id`、`supersedes` 只出现在 R21 之后新写或经 `adopt` 迁移的记录里。`claim_id` 是记录身份，不随 `state`、`head` 或依据更新改变；同一叶子的关系图沿 `supersedes` 从新记录指向旧记录，未被后继记录指向的记录是当前 tip。旧记录没有 `claim_id` 时按 §4.5 的稳定 legacy ID 参与关系解析。`supersedes` 必须指向同一叶子且只能指向一个 ID。

无。占位文件 `cmd/anydoor/dist/.gitkeep` 提交进仓库，`cmd/anydoor/dist/` 下其余文件由 `.gitignore` 忽略。

## 6. 行为
1. **嵌入目录总是存在**：`embed.go` 是 `//go:embed all:dist`；占位文件保证没构建前端时也能编译（`go run ./cmd/anydoor --dev`、`go test ./...` 不需要先构建前端）。此时生产模式下访问 `/` 返回一页静态说明"前端还没有构建：在仓库根运行 make build（或 task build）"（`B.02` §5，`P.09` K187）。
2. **输出目录**：`bin/`（本机构建）、`dist/`（`O.03` 的发布归档）、`.anydoor-dev/`（开发数据目录）都不提交，列入 `.gitignore`；它们是 `G.03-R1` 一级目录表之外允许出现的输出目录（`P.09` K188）。
3. **增量**：`gen` 每个生成器自己判断输入是否变化；`build` 每次完整复制前端产物（几 MB，不做增量，避免旧文件残留进程序）。
4. **失败即停**：任何一步失败立即以非零退出码结束，后面的步骤不执行。

## 7. 不变量
- `make <目标>`、`task <目标>` 与直接执行底层命令的效果完全相同。
- 程序里嵌入的前端就是本次 `pnpm -C web build` 的产物，没有旧文件。
- 构建过程不访问模型 API，不读取任何密钥（`O-R4`）。

## 8. 错误处理
| 情况 | 结果 |
|---|---|
| `web/dist/` 不存在 | 退出 1，提示先构建前端 |
| `git` 不可用或不在仓库里（例如源码压缩包） | 版本为 `0.0.0-dev`、提交为 `unknown`、时间为 `1970-01-01T00:00:00Z`，打印一行警告 |
| 工具版本与 `O-R2` 不符 | `check` 退出 1 并写出期望版本；`build` 只警告 |
| `Makefile` 与 `Taskfile.yaml` 的目标不一致 | `tools/build` 的测试失败 |

## 9. 性能与资源
在 `U.17` 的参考机上：`gen` ≤ 30 秒（字体未变时）；`build` ≤ 3 分钟；`check` ≤ 8 分钟。

## 10. 验收标准
1. 新克隆的仓库按 `G.15` §3 装好工具后，在 Windows、macOS、Linux 上 `build` 都能产出可运行的 `bin/anydoor`；Windows 上不装 `make`，用 `task build` 或底层命令同样成功。
2. 不构建前端直接 `go build ./cmd/anydoor` 成功；运行后访问 `/` 看到"前端还没有构建"的说明。
3. 同一提交连续两次 `build`，`bin/anydoor` 的 SHA-256 相同。
4. `anydoor --version` 输出的版本、提交、时间与 §4.2 一致；在 `v0.1.0` 标签上为 `0.1.0`，之后第 3 个提交为 `0.1.0-dev.3`。
5. `check` 在干净的工作区通过；手改一个生成物后 `check` 失败并指出差异文件。
6. `dev` 下按 Ctrl+C，后端和 Vite 两个进程都退出，没有残留进程（三个平台）。

### 实施卡
- 要建 / 要改的文件：`go.mod`（仓库的 Go 模块文件，没有别的叶子拥有它，`P.09` K196）、`Makefile`、`Taskfile.yaml`、`tools/build/main.go`、`tools/build/version.go`、`tools/build/build_test.go`、`tools/build/build_slow_test.go`（`O01-T5`，构建标签 `slow`）、`tools/dev/main.go`、`tools/dev/proc_windows.go`、`tools/dev/proc_other.go`、`tools/dev/dev_test.go`、`tools/relay/main.go`、`tools/relay/docs.go`（读设计文档与实施卡）、`tools/relay/pack.go`（拼任务包）、`tools/relay/check.go`、`tools/relay/status.go`、`tools/relay/relay_test.go`、`tools/relay/testdata/tree/**`（样例设计树）、`docs/relay/.gitkeep`、`tools/versions.txt`、`cmd/anydoor/dist/.gitkeep`、`.gitignore`（加 `bin/`、`dist/`、`.anydoor-dev/`、`cmd/anydoor/dist/*`、`!cmd/anydoor/dist/.gitkeep`）。
- R21 只改 claim 解析相关文件：`tools/relay/main.go`、`tools/relay/pack.go`、`tools/relay/check.go`、`tools/relay/status.go`、`tools/relay/relay_test.go`。既有 O.01 文件保持不变。
- R22（`P.09` K475）只改：`tools/relay/main.go`、`tools/relay/pack.go`、`tools/relay/status.go`、`tools/relay/relay_test.go`。`start` 增加 `--prereq-of <叶子>`，必须与 `--slice` 同用；目标必须是同片当前 tip 且 `state=claimed`，否则拒绝；`deliverSlice` 跳过该叶检查，保持 `claimed`、不写 `head`；新 claim 写 `prereq_of`；其他片内 claimed 叶照常检查；`relay slice` 不变。
- 不许碰的文件：`tools/gen/`（`G.16`）、`cmd/anydoor/*.go`（`B.02`；"前端还没有构建"页面由 `B.02` 的实施任务做）、`web/`（只调用其脚本）、`.github/`（`O.02`）、`tools/release/`（`O.03`）。
- 函数签名：命令行见 §4.2、§4.3；`tools/build/version.go`：`func Version(repoDir string, preview bool) (version, commit, date string, err error)`。
- 测试用例：
  - `O01R21-T1 claim ID`：新 claim 生成稳定 `claim_id`；没有 ID 的历史 claim 生成同一 `legacy:` ID；改变 `state` 或 `head` 不改变 legacy ID；同一 claim 在多个 refs 出现时只保留一个记录。
  - `O01R21-T2 当前 tip`：历史 `merged` 被当前 `claimed` supersede 后，`status`、`start`、`check`、`slice`、`stale` 都使用当前 claim；旧 merged 不覆盖当前进度。
  - `O01R21-T3 adopt`：`adopt <叶子> --supersede <claim-id>` 只修改当前工作区 claim，补写稳定 ID 和 supersedes；未知目标、跨叶目标、重复 ID、多个 tip 和环均拒绝且不修改历史记录。
  - `O01R21-T4 统一冲突`：关系图不完整或冲突时，统一入口返回叶子和 claim ID；无关叶子的正常领取不被冲突历史错误阻塞；关系修复后恢复正常。
  - `O01R21-T5 共享片范围`：两个独立叶子的 `base/head` 与 slice 按各自当前 claim 解析，旧 merged claim 不进入共享片检查范围。
  - `O01R22-T1 片内前置修复`：片内叶 A 检查不通过时，`start B --slice s` 仍拒绝；`start B --slice s --prereq-of A` 成功，A 保持 `claimed` 且无 `head`，B 的 claim 含 `prereq_of=A`；目标非同片、非 claimed、不存在或未配 `--slice` 均拒绝且不写文件；另一个不通过的片内叶仍阻止领取；`relay slice s` 在 A 未通过时失败，全部通过后 A、B 标 `delivered`。
  - `O01-T1 版本`：用临时 git 仓库造出"在标签上""标签后 3 个提交""有未提交修改""没有标签""不是 git 仓库"五种情况，`Version` 结果与 §4.2、§8 一致
  - `O01-T2 目标一致`：解析 `Makefile` 与 `Taskfile.yaml`，目标名集合都等于 §4.1 的八个
  - `O01-T3 复制`：`web/dist` 样例复制进临时的 `cmd/anydoor/dist` 后文件逐个相同，旧文件被清掉，`.gitkeep` 保留
  - `O01-T4 缺前端`：`web/dist/index.html` 不存在 → 退出 1
  - `O01-T5 可复现`：§10 验收 3；要完整构建两次、耗时长，放在带构建标签 `slow` 的测试文件里（`go test -tags slow ./tools/build/`），不进平时的 `go test ./...`；CI 每晚跑（`O.02` §6.3，`P.09` K196）
  - `O01-T6 dev 退出`：§10 验收 6（用两个假子进程代替 `anydoor` 与 Vite）
  - `O01-T7 relay 解析`：用测试目录里的一小棵样例设计树，读出叶子状态、实施卡的白名单与测试用例编号，结果与样例一致
  - `O01-T8 relay start`：叶子是"草稿" → 拒绝；已被领取 → 拒绝；白名单与另一个已领取的叶子重叠 → 拒绝；正常 → 建分支、写 `docs/relay/<叶子>.json`、插入领取记录、任务包里有 `G.02.02` 规定的全部文档且不含同级叶子的正文
  - `O01-T9 relay check`：在临时 git 仓库里分别制造 `G.02.06-R14` ①–⑥ 的违规，每种都被对应的一项拦下；全部合规时通过；实施卡逐个写出的文件在"不许碰"的目录下也允许
  - `O01-T10 relay diff / stale`：领取后改动样例树里的一份文档 → `diff` 列出它和改动的小节，`check` 第 ⑥ 项不通过，`start --resume --accept-docs` 之后通过；只改状态和变更记录不算改动；冻结的叶子正文变化 → `stale` 列出它、`status` 显示"已冻结"并提示；`stale --accept` 对没冻结的叶子、设计仓库有未提交修改时报错，成功后 `docs_commit` 更新、`state` 不变，再跑 `stale` 不再列出，再 `--accept` 一次提示"不用更新"
  - `O01-T11 relay status`：两个已领取的叶子、一个桩、一份有"不符合"的评审记录都出现在输出里；测试用例覆盖数正确
  - `O01-T12 relay start --slice / slice`：片名不合规 → 拒绝；第一个叶子从 `main` 建 `slice/<片名>`，`base` 是 `main` 的提交；上一个叶子越界时领下一个被拒绝并打印原因，改好后能领，上一个标为 `delivered`、`head` 正确，仍在同一个分支上；后一个叶子改了前一个叶子"不许碰"的目录，两个叶子按各自的范围检查都通过；`status` 显示"片内已完成"；有未提交改动时 `slice` 报错；`slice` 全部通过后最后一个叶子也标为 `delivered`；领取记录里的 `base` 或 `head` 提交不存在时，`base`、`head` 一起退回分叉点（只有 `head` 不存在也一样）
- 允许使用的依赖：Go 标准库。
- 第 1 片的桩（`G.02.06-R10`，`P.09` K196）：`O.01` 的 `check`、`lint`、`build` 要调用还没实现的工具和程序，按它们将来的位置各写一个最小桩，第一行写 `STUB(<叶子>)`：`cmd/anydoor/main.go`、`cmd/anydoor/embed.go`、`cmd/anydoor/console_windows.go`、`cmd/anydoor/console_other.go`（`B.02`：只做 `--version`、`/api/v1/health`、嵌入前端与"前端还没有构建"页、`--dev` 代理、优雅关闭）；`cmd/anydoorctl/main.go`、`cmd/anydoorctl/console_windows.go`、`cmd/anydoorctl/console_other.go`（`B.08`：只做 `version`；两个程序的 `console_*.go` 是 Windows 控制台 UTF-8 编码，`P.09` K198）；`tools/gen/main.go`（`G.16`）、`tools/depcheck/main.go`（`G.03`）、`tools/lint/quirkscheck/main.go`、`tools/lint/typenamecheck/main.go`（`G.05.05`）：只打印"还没有实现"并以 0 退出；`web/package.json`、`web/index.html`、`web/tsconfig.json`、`web/src/main.ts`、`web/scripts/stub.mjs`（`W.01`、`W.02`、`W.12`：一个不用 React 的空白页，`lint` = `tsc --noEmit`，`test`、`test:e2e`、`test:visual` 只打印还没有测试）。
- 禁止事项：`G.02.05` 全部；另：不写 shell 脚本；构建时间不取当前时间；不把 `web/dist-perf/` 或测试页面复制进 `cmd/anydoor/dist/`。
- 完成标志：`G.14` 全部条件；§10 六条验收通过；`tools/relay` 合并后，下一个叶子按 `G.02.06` 正常领取（不再走 §5 例外）。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-11-23 | 首版 | 第 10 棒；`P.09` K186–K188 |
| 2026-11-23 | 加 `tools/relay`（§4.5、§5、实施卡、`O01-T7`–`T11`）；名字随产品改名 | 第 10 棒；`P.09` K194、K195 |
| 2026-11-23 | 状态改为"已审"（用户同意开始第 1 片，2026-11-23 10:51） | `G.02.01-R2` |
| 2026-11-23 | 实施卡补 `go.mod`、第 1 片的桩清单；`check` ③ 在 `allow.txt` 之前读 `G.10`；`O01-T5` 用构建标签 `slow` | 第 1 片开工前；`P.09` K196 |
| 2026-11-23 | §4.5 加 `start --resume --accept-docs`；§5 写明文档指纹的算法；`O01-T10` 相应补充 | 第 1 片实施中定下的细节（`G.02` §4 自主决定，回写文档） |
| 2026-11-23 | 实施卡桩清单补 `console_windows.go`、`console_other.go`；§4.5 `status` 的评审意见判断改为按表格"结论"列 | 第 1 片交叉评审第 12、14 条；`P.09` K199 |
| 2026-11-23 | 状态改为"冻结"：第 1 片 squash 合并进代码仓库 `main`，提交 `30d74040f63be2dbf39a88b4695dd94b90b7b5a7`（`G.02.06-R21`） | 用户批准合并（`G.08-R3`）；三轮验证、交叉评审 14 条全部处理（代码仓库 `docs/relay/O.01.review.md`） |
| 2026-11-23 | 状态从"冻结"改回"已审"：§4.5 加 `stale --accept`、`status` 显示冻结的叶子；`O01-T10` 补充 | 冻结后第一次跑 `stale` 就列出了 O.01（`G.02.06-R21` 的措辞改动），但工具没有"复查后代码不用改"的处理办法；`status` 仍显示"等设计方冻结"。`P.09` K200 |
| 2026-11-23 | 重新冻结：修复 `fix/O.01-stale` squash 合并进代码仓库 `main`，提交 `04db0fe0c676448ee62a0c8860f92969ca5e45b1`（`G.02.06-R21`） | 用户批准合并（`G.08-R3`）；第 2 轮评审 8 条全部符合（代码仓库 `docs/relay/O.01.review.md`）；`P.09` K200 |
| 2026-11-23 | 状态从"冻结"改回"已审"：§4.5 加 `start --slice`、`slice`，`check` 按领取范围比较、逐个写出的文件优先于"不许碰"的目录；§5 加 `slice`、`base`、`head`；实施卡加 `O01-T12`、`O01-T9` 补一条 | 用户决定契约片整片验证评审；`P.09` K208 |
| 2026-11-23 | `O01-T12` 补"提交不存在时 base、head 一起退回分叉点" | 第 3 轮评审第 10 条（不符合） |
| 2026-11-23 | 重新冻结：第二次修复 `fix/O.01-slice` squash 合并进代码仓库 `main`，提交 `a40de57fdebd4d2ec73cef635fc7bc1ffce22a47`（`G.02.06-R21`） | 第 3 轮评审 12 条，第 10 条不符合已修复并复核；按 `G.08-R3`（K209）由验证者合并 |
| 2026-12-11 | 状态从"冻结"改回"已审"：按 `P.09` K472 重开 claim 解析 R21；新增稳定 `claim_id` / `supersedes` 关系、统一当前 tip 解析和受控 `adopt`，并补 O01R21-T1–T5；历史 claim 不改、不删 | K472；消除历史 merged claim 覆盖当前重开 claim |
| 2026-12-11 | 增加 R22：`start --slice --prereq-of` 片内前置修复领取与 O01R22-T1；整片门禁不变 | `P.09` K475；W.06.19/W.06.17 领取循环 |
