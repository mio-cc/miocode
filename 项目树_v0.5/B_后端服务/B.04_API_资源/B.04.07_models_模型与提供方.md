# B.04.07 models 模型与提供方

| 项 | 内容 |
|---|---|
| 编号 | B.04.07 |
| 类型 | 实施 |
| 上级 | B.04 API 资源 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 引09 |
| 最后修改 | 2026-12-09 |

## 1. 职责
列出可用模型，管理模型提供方（含密钥）、测试连接、价格表。

## 2. 不做什么
- 不实现业务逻辑（调用内核或产品层）
- M1 仅 GET /models；其余 §4 接口均不注册，不做网络发现、密钥管理或测试连接。

## 3. 继承的上级约束
`B-R1`–`R4`、`B.03`、`B.04-R1`–`R4`。

## 4. 接口
| 方法 | 路径 | 说明 | 请求 → 响应 |
|---|---|---|---|
| GET | `/models` | 可用模型（不含密钥）：`{ref, provider, window, caps, priced, effort}`（`effort`：这个模型支持的思考强度，`C.16`） | → `Model[]` |
| POST | `/models/count-tokens` | 估算一段文字的 tokens（按模型的分词器，没有时按通用估算） | `{text, model?}` → `{tokens, exact}` |
| GET | `/providers` | 提供方列表（密钥只显示末 4 位） | → `Provider[]` |
| POST | `/providers` | 新增：`E.10.01` §4.3 的提供方配置，另加 `secret`（明文，只在这一次请求里；写入密钥库后 `auth.secret` 记为密钥名，不进配置文件） | → 201 |
| PUT | `/providers/{name}` | 修改；`secret` 缺省表示不改 | → `Provider` |
| DELETE | `/providers/{name}` | 删除（同时删除密钥；被图使用时 409 列出受影响的图） | → 204 |
| POST | `/providers/{name}/test` | 测试连接：发一次最小请求，返回可用模型和能力 | → `{ok, models, caps, error?}` |
| GET | `/pricing` · PUT `/pricing` | 价格表（版本化，`E.09.03`） | → `PricingTable` |
| GET | `/connections` | 连接列表（`C.16`）：密钥只给 `secret_tails`（末 4 位，`C.16-R6`）；模型连接带 `models[]`（`C.16-R7`） | → `Connection[]` |
| POST | `/connections` | 新建 `{type, name, values, secrets}`：`secrets` 写入密钥库后立刻丢弃 | → 201 `Connection` |
| GET | `/connections/{id}` · PUT · DELETE | 读取；修改 `{name?, values?, secrets?}`（`secrets` 缺省表示不改）；删除（同时删密钥；被图或包使用时 409 并列出，见 `usages`） | → `Connection` / 204 |
| POST | `/connections/{id}/test` | 测试连接；模型连接顺带读取模型列表 | → `ConnectionTest {ok, state, error?, models?}` |
| GET | `/connections/{id}/usages` | 谁在用：扫描所有图和包（`C.16-R4`） | → `ConnectionUsages` |
| GET | `/connection-types` | 各包声明的连接类型与表单字段（含 `suggestions`，`C.16-R8`） | → `ConnectionType[]` |

## 5. 行为
- 密钥只在请求体里出现一次，写入密钥库后请求体立刻丢弃；请求日志里不记录这几个接口的请求体（`S.03`）。
- "测试连接"的结果按提供方缓存 5 分钟。
- 前端界面只通过 `/connections`（`C.16`，本文 §4，`P.09` K178）管理连接，包括模型提供方；本文的 `/providers` 是同一份数据的旧路径，保留给 `anydoorctl` 和别名（`C.16-R9`，`P.09` K144）。`/pricing` 仍由前端的"设置 › 预算与用量 › 价格表"使用（`W.09.02`）。
- 删除时检查引用：扫描所有图里资源节点的 `provider` 字段。
- M1 GET /models 等 B.06.08 和 B.04.09 合并后实施，只调用 App.Models().List；B.04.09 的 sessions.go 先交付共用 ref 检查函数。不得通过 llm.Source 调用不存在的 Providers，也不在 HTTP 层枚举配置、合并能力或调用联网 ListModels。
- 返回 gen.Model[]：显式静态模型加演示 fake 默认模型，Ref按第一个斜线拆分，Priced=false，能力已由产品层合并，空effort省略；Models为空的提供方不伪造模型。API不回显provider配置，服务失败按500，不返回半份列表。

## 6. 不变量
- 响应结构与 OpenAPI 声明一致

## 7. 错误处理
按 `B.03.03` 映射。

## 8. 验收标准
1. 每个接口一个成功用例、一个失败用例（`B.04-R3`）

### 实施卡
- 要建 / 要改的文件：`internal/api/models.go`、`internal/api/models_test.go`、`internal/api/routes.go`、`internal/api/server.go`
- 说明：`internal/api/routes.go` 只许追加本叶子的路由（`s.handle("METHOD /api/v1/…", s.handleXxx)` 一行一条）；`internal/api/server.go` 只许给 `Deps` 追加本叶子要用的依赖字段、在 `NewServer` 里补上它的缺省值和检查。已有的路由、字段和检查一个都不改（`P.09` K406 ②）

- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例（M1，`B.04.15` §4.1）：
  - `B0407-T2 密钥不回显、不落日志`：M1覆盖GET /models成功、空数组与服务失败500，响应按B.04.15 Model[]校验；经App静态配置验证显式模型、空Models提供方、演示默认、合并能力/effort/priced和排序；每个ref用sessions.go包内函数验证，含斜线的model ID合法。响应与日志均无密钥、URL、headers、auth、keys或其他提供方配置值，断言目录调用不发上游HTTP/真实模型请求；其余提供方管理断言留后续用例。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - `B0407-T1 增删改`（M2）
  - `B0407-T3 测试连接`（M2）
  - `B0407-T4 删除被引用 409`（M2）
  - `B0407-T5 连接`（M4）：新建带 `secrets` → 响应和请求日志里都没有明文、只有 `secret_tails`；`PUT` 不带 `secrets` 时密钥不变；`/test` 返回 `models`；`/usages` 列出引用它的图和包；被引用时删除 409
  - `B0407-T6 两条路径同一份数据`（M4）：经 `/connections` 新建的模型连接在 `/providers` 里可见，反之亦然（`C.16-R9`）
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 固定M1仅GET /models及B.06.08/B.04.09依赖、静态离线目录与完整T2，顶格白名单完整登记routes/server | P.09 K461；修复旧白名单行遗漏并禁止HTTP层猜测上游模型 |
| 2026-11-23 | §4 `/models` 写明 `effort`；新增 `count-tokens` | 第 8 棒写 `W.07.03`、`W.07.07`；`P.09` K113 |
| 2026-11-23 | §5 写明前端只用 `/connections`，`/providers` 为旧路径 | 第 9 棒写 `W.09.04`；`P.09` K144 |
| 2026-11-23 | §4 补 `/connections`、`/connection-types` 接口及实施卡（`C.16` 已定义、前端在用，但本文没有登记） | W 全枝复查；`P.09` K178 |
| 2026-11-24 | `POST /providers` 的请求体改为提供方配置（按协议，ADR-011） | `P.09` K250 |
| 2026-12-05 | 实施卡按 M1 接口清单整理：白名单只留顶格一行里的 `models.go`、`models_test.go`（`relay` 只读顶格那一行）；T1、T3–T6 移入"在其他叶子跑的测试用例"，去掉"标 M2"的写法。T2 在 M1 只跑 `GET /models` 的部分，提供方增删改的断言随 T1 在 M2 跑。编号不变，状态仍为草稿 | `P.09` K288 |
| 2026-12-04 | M1 白名单收窄为 `models.go`、`models_test.go`；T2 加 `ref` 写法断言（共用 `sessions.go` 检查函数）；T1、T3–T6 标 M2 | 沟通.md Q8、Q9 答复 |
| 2026-12-05 | 实施卡白名单加 `internal/api/routes.go`、`internal/api/server.go`（只许追加本叶子的路由和依赖字段）。状态仍是草稿，随第 ⑦ 片开放改已审 | `P.09` K406 ② |
