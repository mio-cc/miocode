# B.04.09 sessions 与 messages 会话

| 项 | 内容 |
|---|---|
| 编号 | B.04.09 |
| 类型 | 实施 |
| 上级 | B.04 API 资源 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 引15 |
| 最后修改 | 2026-12-09 |

## 1. 职责
会话和消息：会话的增删改、挂图、消息列表、发送消息（交给对话 Agent）、中止回复。

## 2. 不做什么
- 不实现业务逻辑（调用内核或产品层）

## 3. 继承的上级约束
`B-R1`–`R4`、`B.03`、`B.04-R1`–`R4`。

## 4. 接口
| 方法 | 路径 | 说明 | 请求 → 响应 |
|---|---|---|---|
| GET | `/sessions?q=&cursor=` | 列表（置顶在前，按更新时间倒序） | → `Page<Session>` |
| POST | `/sessions` | 新建 `{title?}` | → 201 `Session` |
| GET | `/sessions/{sid}` | 详情 | → `Session` |
| PATCH | `/sessions/{sid}` | 改标题、置顶、当前图、编排者模型、思考强度 `orchestrator_effort`（`C.10-R6`）、`last_location`（`C.10-R3`） | → `Session` |
| DELETE | `/sessions/{sid}` | 软删除（不删除图，`C.10-R1`） | → 204 |
| POST | `/sessions/{sid}/graphs` · DELETE `/sessions/{sid}/graphs/{gid}` | 挂上、取下图 | → `Session` |
| GET | `/sessions/{sid}/messages?cursor=&before=` | 消息（倒序分页，用于向上滚动加载） | → `Page<Message>` |
| POST | `/sessions/{sid}/messages` | 发送用户消息：`{content, selection?, refs?}`（`refs` 见 `C.10-R7`）；立即返回用户消息和"回复中"的助手消息，回复通过会话流推送 | → 202 `{user_message, assistant_message_id}` |
| POST | `/sessions/{sid}/messages/{mid}/stop` | 中止正在生成的回复 | → 204 |
| POST | `/sessions/{sid}/messages/{mid}/retry` | 重新生成这条回复 | → 202 |
| POST | `/sessions/{sid}/messages/clear` | 清空对话记录（软删除消息和会话摘要；图、运行不受影响） | → 204 |
| POST | `/sessions/{sid}/uploads` | 上传附件（multipart，单个 ≤ 20MB）到会话工作区 | → 201 `{ref, name, size}` |
| GET | `/sessions/{sid}/files?q=` | 可引用的文件：本会话上传的 + 允许目录里的（`S.06`），最多 50 条 | → `{items: [{path, name, size, source: session\|allowed}]}` |
| GET | `/sessions/{sid}/context?draft_chars=&selection=&refs=` | 估算下一次发送的上下文用量（按当前编排者模型的窗口和配方，`B.06.02.01`） | → `ContextUsage {window, used, parts[{kind, tokens}], auto_compact_at}` |
| POST | `/sessions/{sid}/compact` | 立即把较早的对话压缩成摘要（`digest`），并写一条系统消息 | → 202 |

## 5. 行为
- 发送消息：写入用户消息 → 写 `message.created` → 交给 `app/chat`（`B.06.02`）异步处理 → 返回 202。
- 同一会话同时只能有一条回复在生成：第二条消息排队（返回 202，前端显示"排队中"），或者用户先中止。
- 会话流见 `B.05.04`。
- M1 实施前置是 B.06.09 完成交付并进入 main：HTTP 只调用 App.Sessions，不直接 import session 子包或 engine/store。仅开放 §4 的会话 CRUD 与挂图/取图；消息及后续接口仍按 M4，不提前注册空处理器。
- PATCH 解码 gen.SessionUpdate 后逐指针映射 app.SessionPatch 的全部六字段，禁止调用 ApplyDefaults；完整响应直接使用服务返回的 Session。nil 表示不改，空模型覆盖清除及 effort/last_location 整体替换沿用 B.06.09。挂图/取图成功后 Get 完整 Session 返回。
- sessions.go 的包内模型 ref 检查按第一个 `/` 分为两段，非空两段合法，空串仅在会话清除覆盖时合法；models.go 复用同一检查函数，因此本叶先于 B.04.07 实施。

## 6. 不变量
- 响应结构与 OpenAPI 声明一致

## 7. 错误处理
按 `B.03.03` 映射。`internal/api/errors.go` 只追加 B.06.09 的会话错误分支，放在通用图错误前：app.IsSessionNotFound → 404 not_found（resource=会话），app.IsSessionInvalid → 400 bad_request（沿用现有 FieldError 结构）。保留既有错误码、statusOf 与其他分类；不得把存储失败误映射成400。请求侧字段/模型 ref 校验仍在 sessions.go，用现有 badRequestError。

## 8. 验收标准
1. 每个接口一个成功用例、一个失败用例（`B.04-R3`）

### 实施卡
- 要建 / 要改的文件：`internal/api/sessions.go`、`internal/api/sessions_test.go`、`internal/api/routes.go`、`internal/api/server.go`、`internal/api/errors.go`
- 说明：`internal/api/routes.go` 只许追加本叶子的路由（`s.handle("METHOD /api/v1/…", s.handleXxx)` 一行一条）；`internal/api/server.go` 只许给 `Deps` 追加本叶子要用的依赖字段、在 `NewServer` 里补上它的缺省值和检查。已有的路由、字段和检查一个都不改（`P.09` K415）

- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例（M1，`B.04.15` §4.1）：
  - `B0409-T1 会话增删改`：覆盖列表、新建、读取、PATCH、删除、挂图与取下图的成功和失败路径（B.04-R3）；PATCH 六字段逐项和组合映射、nil 字段不默认化、完整 Session 响应；缺失会话404、未挂图/非法 effort/空 patch 400，服务失败500；挂图与取图返回最新完整 Session。
  - `B0409-T5 模型引用写法`（Q8 答复）：`PATCH` 会话的非空 `orchestrator_model` 及每个 orchestrator_effort 键必须是 `<提供方>/<模型 id>`，按第一个 `/` 分开，两段均非空，模型 id 可继续含 `/`；orchestrator_model 空串清除覆盖。非法 ref 返回400 bad_request且会话不变。检查函数放 sessions.go，不导出，models.go 共用，不新建文件。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - `B0409-T2 发送与流式回复`（M4，消息接口开放时）
  - `B0409-T3 中止`（M4）
  - `B0409-T4 同时只有一条回复`（M4）
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 增补 B.06.09 前置、六字段 HTTP 映射/完整响应、空模型清除与会话错误分类；精确授权 errors.go 增量，M1 仅会话 CRUD/挂图 | P.09 K461；避免 API 调用不存在服务或遗漏错误白名单 |
| 2026-11-23 | PATCH 可改 `orchestrator_effort` | `P.09` K74 |
| 2026-11-23 | §4 新增清空、上传、可引用文件、上下文估算、压缩五个接口；发送消息带 `refs` | 第 8 棒写 `W.07.07`；`P.09` K113 |
| 2026-12-05 | 实施卡按 M1 接口清单整理：T2、T3、T4 移入"在其他叶子跑的测试用例"（M4），去掉"标 M2"的写法；T1 写明覆盖的 6 个 M1 接口。编号不变，状态仍为草稿 | `P.09` K288 |
| 2026-12-04 | 新增 `B0409-T5`（非法 `orchestrator_model` 返回 400 `bad_request`，检查函数在 `sessions.go`）；T2–T4 标 M2 | 沟通.md Q8、Q9 答复；`B0415-T2` |
| 2026-12-05 | 实施卡白名单加 `internal/api/routes.go`、`internal/api/server.go`（只许追加本叶子的路由和依赖字段）。状态仍是草稿，随第 ⑦ 片开放改已审 | `P.09` K415 |
