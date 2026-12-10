# B.07.05 数据目录布局

| 项 | 内容 |
|---|---|
| 编号 | B.07.05 |
| 类型 | 实施 |
| 上级 | B.07 platform 平台层 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 新、P.09 K238/K244、Q109 |
| 最后修改 | 2026-12-10 |

## 1. 职责
规定数据目录的位置和内部布局；提供取路径、收紧权限、原子写文件的函数，平台层和其他代码都通过它取路径。

## 2. 不做什么
- 不规定备份策略（`O.07`）
- 不读配置文件（数据目录在读配置文件之前确定，`B.07.03`）

## 3. 继承的上级约束
`B.07-R1`–`R6`、`S.11` §1、`S.11-R8`、`G.11` §3（`data.dir`）。

## 4. 接口
```go
// internal/platform/datadir/datadir.go
type Dir struct{ Root string }                 // Root 是绝对路径

// Resolve 确定数据目录：flag（--data-dir）> 环境变量 ANYDOOR_DATA_DIR > 开发模式 ./.anydoor-dev > 默认位置。
func Resolve(flag string, dev bool) (string, error)
// DefaultDir 是 goos 上的默认位置（纯函数，三平台都能在任一平台上测）。
func DefaultDir(goos string, getenv func(string) string, home string) string
// Open 创建缺失的目录、收紧根目录权限、清空 tmp/。
func Open(root string) (Dir, error)

func (d Dir) DB() string            // anydoor.db
func (d Dir) Config() string        // anydoor.yaml
func (d Dir) Token() string         // token
func (d Dir) Port() string          // port
func (d Dir) Lock() string          // anydoor.lock
func (d Dir) Secrets() string       // secrets.enc
func (d Dir) SecretsIndex() string  // secrets.index.json
func (d Dir) Blobs() string         // blobs/
func (d Dir) Workspaces() string    // workspaces/
func (d Dir) Extensions() string    // extensions/
func (d Dir) MCP() string           // mcp/
func (d Dir) Skills() string        // skills/
func (d Dir) Logs() string          // logs/
func (d Dir) Tmp() string           // tmp/

// Restrict 把 path 收紧到只有当前用户能访问。
func Restrict(path string) error
// WritePrivate 原子写：同目录临时文件 → 写入 → Restrict → 改名覆盖（Windows 上目标正被打开时退避重试，最多 2 秒）。
func WritePrivate(path string, data []byte) error
// IsPrivate 判断 path 是否只有当前用户能访问（Unix：同组和其他用户没有权限；Windows：DACL 里只有当前用户的允许项）。
func IsPrivate(path string) (bool, error)
// ExpandPath 展开 ~、$VAR、${VAR}（Windows 另认 %VAR%），相对路径按 base 转绝对路径（base 为空时按当前目录，G.11-R6）。
func ExpandPath(p, base string) (string, error)
```
默认位置：
| 系统 | 位置 |
|---|---|
| Windows | `%APPDATA%\AnywhereDoor`；`APPDATA` 为空时 `<home>\AppData\Roaming\AnywhereDoor` |
| macOS | `<home>/Library/Application Support/AnywhereDoor` |
| Linux 等其他 | `$XDG_DATA_HOME/anydoor`；`XDG_DATA_HOME` 为空或不是绝对路径时 `<home>/.local/share/anydoor` |

开发模式的 `./.anydoor-dev/` 相对当前工作目录，转成绝对路径。`flag` 和环境变量里的 `~`、`$VAR` 先展开再转绝对路径（`G.11-R6`）。

```
<DataDir>/
├── anydoor.db            # SQLite（WAL：另有 -wal、-shm 文件）
├── anydoor.db.bak-*      # 迁移前备份，保留 3 份（E.07.03）
├── anydoor.yaml          # 配置
├── token                 # 本机 token
├── port                  # 当前端口（运行时）
├── anydoor.lock          # 单实例锁
├── secrets.enc           # 仅在文件后端时存在
├── secrets.index.json    # 密钥名、末 4 位、更新时间（不含密钥值，B.07.02）
├── blobs/ab/cd/<hash>    # 内容寻址存储
├── workspaces/<run_id>/  # 运行工作区（文件工具、代码沙箱）
├── extensions/<名>/      # 已安装扩展包；extensions/.pending/ 由扩展安装的叶子建
├── mcp/<名>/             # MCP stdio 服务的工作目录
├── skills/<名>/          # 用户安装的技能
├── logs/                 # anydoor-YYYYMMDD.log
└── tmp/                  # 临时文件，启动时清空
```

## 5. 行为
- `Open`：`MkdirAll` 根目录和 7 个子目录（`blobs`、`workspaces`、`extensions`、`mcp`、`skills`、`logs`、`tmp`）；`Restrict` 根目录（子目录和以后建的文件继承）；`tmp/` 先整个删掉再重建。根目录不是绝对路径：返回错误。
- `Restrict`：
  - Unix：目录 `0700`，文件 `0600`。
  - Windows（`golang.org/x/sys/windows`）：DACL 设为受保护（不再继承上级目录的权限），只有一条"当前用户完全控制"；目录上这一条可被子目录和文件继承。
- `WritePrivate`：临时文件名 `.<文件名>.tmp-<随机>`，写完 `Sync`、关闭、`Restrict`，再改名覆盖目标；任何一步失败删掉临时文件。
  - Windows：Go 的 `os.Open` / `os.ReadFile` 打开文件时不带 `FILE_SHARE_DELETE`，目标文件这时正被别的句柄打开（例如 `B.07.03` 的热更新在轮询读它），改名覆盖会返回 `ERROR_ACCESS_DENIED` 或 `ERROR_SHARING_VIOLATION`。遇到这两种错误时退避重试（1 毫秒起、每次翻倍、最长 100 毫秒一次），总共最多 2 秒；还不行才返回错误（`P.09` K244）。其他错误不重试。Unix 上改名覆盖不受打开的句柄影响，不重试。
- 路径计算集中在这个包里，其他代码不自己拼数据目录下的路径（`B.07-R6`）。

## 6. 不变量
- 所有持久化文件都在数据目录内
- `Restrict` 之后，Unix 上同组和其他用户没有任何权限；Windows 上 DACL 只有当前用户一条

## 7. 错误处理
数据目录建不了或不可写：`Open` 返回 `datadir: 数据目录 <路径> 不可写：<原错误>`（`B.01` §3 原样打印）。

## 8. 验收标准
1. 三平台默认位置
2. 子目录自动创建，权限只有当前用户
3. tmp 启动清空
4. 原子写不留临时文件
5. Windows 上覆盖正被读取的文件也能成功（`B.07.03` 热更新与写配置同时发生）

### 实施卡
- 本轮 R21 修复以单叶 R23 修复片 `m1-fix-b0705-t5-timing` 领取；当前 `tools/relay start` 不支持直接创建 `fix/` 前缀分支，故设计方以单叶 slice 组织，片名记录在领取信息。
- 要建 / 要改的文件：`internal/platform/datadir/datadir.go`、`internal/platform/datadir/datadir_test.go`
- 仅为准确测量 T5 的改名重试段，将原子写主体抽为未导出的 `writePrivate(path, data, replace)`；公开 `WritePrivate` 仍调用相同主体，并传入原平台 `renameReplace` 与现有 `renameRetryFor`。不得改变生产重试算法、默认 2 秒期限、退避间隔或任何外部行为。
- T5 永久占用分支继续通过 `writePrivate` 执行真实临时文件准备、`Sync`、`Restrict` 和失败清理；测试传入的 replace 包装在调用真实 `renameReplace(tmp, dst, renameRetryFor)` 前记录起始时间，调用返回后立即保存耗时，再原样返回其结果。耗时必须在 `writePrivate` 执行临时文件清理和错误包装前记录；准备与清理均不计入重试耗时。
- T5 保持测试 override `renameRetryFor=300ms`、既有 `[300ms,800ms)` 计时断言、目标占用失败返回和无临时文件断言；不删除/跳过/放宽现有断言，不改生产 2 秒上限。
- 不许碰的文件：`internal/platform/datadir/rename_windows.go`、`internal/platform/datadir/rename_other.go`、`internal/platform/datadir/perm_unix.go`、`internal/platform/datadir/perm_windows.go`、`internal/platform/datadir/perm_windows_test.go`、`internal/platform/datadir/perm_unix_test.go`、`go.mod`、`go.sum`、`schema/`、`gen/`、`engine/store/`、其他 `internal/platform/` 包。
- 测试用例：
  - `B0705-T1 默认位置`：`DefaultDir` 在 windows、darwin、linux 三个 `goos` 下各至少两种环境（有无 `APPDATA` / `XDG_DATA_HOME`，`XDG_DATA_HOME` 是相对路径）得到 §4 表里的路径；`Resolve` 的四级优先级（flag、环境变量、开发模式、默认），flag 里的 `~` 被展开、相对路径转成绝对路径
  - `B0705-T2 创建与权限`：`Open` 一个不存在的目录后 7 个子目录都在；根目录权限只有当前用户（Unix 查 mode；Windows 查 DACL 受保护、只有一条、SID 是当前用户）；`WritePrivate` 写的文件同样；`Open` 一个相对路径返回错误
  - `B0705-T3 tmp 清空`：`tmp/` 里放文件和子目录，再次 `Open` 后 `tmp/` 是空的，其他子目录里的文件还在
  - `B0705-T4 原子写`：`WritePrivate` 覆盖已有文件后内容是新的，目录里没有 `.tmp-` 文件；目标所在目录不存在时返回错误、不留临时文件
  - `B0705-T5 覆盖正被读取的文件`：目标文件被 `os.Open` 打开、100 毫秒后才关闭时，`WritePrivate` 成功、内容是新的；另一个 goroutine 不停地 `os.ReadFile` 时连续写 100 次都成功；永久占用时返回错误且不留临时文件。R21 下 Windows 永久占用子例的测试专用 `renameRetryFor` 为 300ms；保留原 `[300ms,800ms)` 计时断言，replace 包装在真实 `renameReplace(tmp, dst, renameRetryFor)` 调用前开始计时，调用返回后立即记录耗时并原样返回结果，且在 `writePrivate` 清理临时文件和包装错误之前完成计时；只测真实改名重试段，不计准备与清理耗时，不改生产的 2 秒 retry 上限。
- 允许使用的依赖：现有标准库、`golang.org/x/sys`；不新增依赖。
- 禁止事项：`G.02.05` 全部。
- 验收：本叶定向及 Windows 验证通过；独立验证者在修复后明确 HEAD 执行全仓测试和 relay check；E.07.04 后续门禁仍须由独立验证者执行，不用重跑覆盖失败结果。


## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-10 | 按 R21 因 B0705-T5 的整仓墙钟计时把 `WritePrivate` 准备耗时混入改名重试指标而重开为已审；本轮仅在 `datadir.go`/`datadir_test.go` 抽取私有 replace seam，将计时起点设于真实 `renameReplace` 调用前、终点设于其返回后立即保存（先于临时文件清理和错误包装）；保留测试专用 300ms 与 `[300ms,800ms)` 断言以及生产重试逻辑不变 | E.07.04 HEAD 674ef86 的全仓门禁记录 1.7237s；`sj/反馈/2026-12-10_B.07.05_T5重试计时越界.md`；按 Q.01-R4 精准修复测试测量边界，不放宽断言 |
| 2026-11-24 | 第 ⑦ 片（`m0-platform`）开工前复查：接口写全（`Resolve`、`DefaultDir`、各路径方法、`Restrict`、`WritePrivate`）；Linux 默认位置的规则；布局加 `secrets.index.json`；本叶子把 `golang.org/x/sys` 加进 `go.mod`；实施卡按 `G.02.06-R24` 重写；状态改为"已审" | `P.09` K239、K240 |
| 2026-11-24 | 状态改为"冻结"：第 ⑦ 片（`m0-platform`）squash 合并进代码仓库 `main`，提交 `4585c9e928fed58c90b0a70cb8e4b08a5248533a`（`G.02.06-R21`） | `relay slice` 通过；评审 9 条全部符合；按 `G.08-R3` 由验证者合并 |
| 2026-11-24 | 冻结后修复：Windows 上 `WritePrivate` 覆盖正被打开的文件时改名失败（`Access is denied`，第 ⑧a 片整仓测试里 `B0703-T3` 偶发失败），改为退避重试；加 `B0705-T5`；状态改回"已审"，修复放进第 ⑧a 片 `m0-server`（`G.02.06-R21`） | `P.09` K244 |
| 2026-11-24 | 状态改为"冻结"：冻结后修复随第 ⑧a 片（`m0-server`）squash 合并进代码仓库 `main`，提交 `8d3377c982ba5e870246e8213bb36bea20b11399`（`G.02.06-R21`） | `relay slice` 通过；评审 10 条（第 4、9 行已修正，第 2、7、10 行按 `P.09` K245 处理），全部已复核；按 `G.08-R3` 由验证者合并 |
