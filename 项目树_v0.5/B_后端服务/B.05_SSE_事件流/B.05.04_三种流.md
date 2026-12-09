# B.05.04 三种流

| 项 | 内容 |
|---|---|
| 编号 | B.05.04 |
| 类型 | 实施 |
| 上级 | B.05 SSE 事件流 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 引09 |
| 最后修改 | 2026-12-10 |

## 1. 职责
定义三条流的路径、内容和权限。

## 2. 不做什么
- 不定义事件内容（`C.06.02`–`C.06.04`）

## 3. 继承的上级约束
`C.06` §2。

## 4. 接口
| 流 | 路径 | 内容 | 前提 |
|---|---|---|---|
| 运行流 | `GET /api/v1/runs/{id}/events?since=<seq>` | `C.06.02` 全部事件 | 运行存在 |
| 图协同流 | `GET /api/v1/graphs/{id}/stream?branch=<名>` | `C.06.03` 全部事件 | 图存在；branch 缺省 main |
| presence 上报 | `POST /api/v1/graphs/{id}/presence?branch=<名>` | `PresenceReport`；成功广播 `C.06.03 presence`（E），204 无响应体 | 图存在；branch 缺省 main |
| 会话流 | `GET /api/v1/sessions/{id}/stream?since=<seq>` | `C.06.04` 全部事件 | 会话存在 |

```go
// internal/api/server.go
func (s *Server) CloseStreams(ctx context.Context) error
```
`CloseStreams` 首次调用后拒绝新 SSE 升级；向图协同流的活动 handler 发独立停止信号，并调用 B.05.01 Center 的 `Shutdown(ctx)` 关闭运行/会话订阅。等待活动 SSE handler 结束受 ctx 限制；重复/并发调用幂等。

## 5. 行为
- 运行结束后，运行流在补发完所有事件并发出终态 `run.status` 后 5 秒关闭（前端不必再连）。
- 图协同流的 `presence`：浏览器通过 `POST /api/v1/graphs/{id}/presence?branch=<名>` 上报（branch 缺省 `main`，请求体 `PresenceReport`，字段规则见 `B.04.15` §4.2；每个认证 actor、graph、branch 每秒最多 2 次）。服务端从 `Caller.Actor` 填 `DataPresence.actor`，不信任或接受请求体中的 actor；校验 graph/branch、scope 容器和 editing 节点属于该 scope 后，将 report 作为整份当前状态映射为 E 级事件广播（不落库、不生成 SSE id）。`editing: []` 清空正在编辑节点；省略 scope 表示 root；cursor 使用该 scope 的图世界坐标，省略 cursor 清除光标。客户端按最后收到的 presence 事件计时，60 秒无更新即移除该 actor 的临时展示；服务端不回放旧 presence。
- **关闭**：`api.Server.CloseStreams(ctx)` 先封闭新 SSE 订阅并调用 Center 服务级 Shutdown；活动 writer 经 B.05.03 发一次 `event: shutdown`、Flush、释放订阅。关闭中的新流请求在 SSE 升级前以 204 结束（不新增错误码）；该方法幂等并受 ctx 限时。`B.02` 必须先调用 `CloseStreams`，再调用 `http.Server.Shutdown`，然后关闭 App/Engine 与存储。
- 一个浏览器标签页通常同时连 3 条流（当前会话、当前图、当前运行）；浏览器对同源 HTTP/1.1 连接数有上限（6 条），所以切换运行时前端必须关闭旧的运行流（`W.04.02`）。

## 6. 不变量
- 每条流只包含自己 C 文档里登记的事件

## 7. 错误处理
图/运行/会话资源不存在：404（在升级为 SSE 之前返回）；`PresenceReport` 结构或图内归属无效：现有 `bad_request`；调用者无权发布 presence：现有 `forbidden`；超过限流：现有 `rate_limited` 并附 `Retry-After`。关闭期间的新 SSE 请求在升级前返回 204，不新增错误码。

## 8. 验收标准
1. 三条流各自的端到端测试（用 `httptest` 起路由；真实启动 `anydoor` 的联调在第 ⑫ 片 `W.12` 的端到端测试里做）
2. 运行结束后流自动关闭
3. presence 超时离开

### 实施卡
- 要建 / 要改的文件：`internal/api/streams.go`、`internal/api/presence.go`、`internal/api/streams_test.go`、`internal/api/routes.go`、`internal/api/server.go`
- 说明：`internal/api/routes.go` 只追加本叶子的路由；`internal/api/server.go` 可在 `Deps` 追加本叶所需的 `GraphEvents`/`Center` 依赖及缺省值检查，并新增 `CloseStreams(ctx)` 服务关闭入口；已有字段与中间件一个都不改。presence 的语义校验和发布调用 `B.06.10` 的公开接口，不在 API 自行访问 `engine/op` 或存储。
- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例：
  - `B0504-T1 运行流`：用 `httptest` 起路由，订阅运行流，收到 `run.created`、`node.state`、终态 `run.status` 后连接在 5 秒内被服务端关闭；`Last-Event-ID` 续传收到错过的事件
  - `B0504-T2 图协同流`：提交一个 Op 后订阅者收到 `op.applied`，事件的 `id` 是图版本号
  - `B0504-T3 会话流`：修改会话后订阅者收到 `session.updated`；不存在的会话在升级为 SSE 之前返回 404
  - `B0504-T4 presence`：`POST /graphs/{id}/presence` 省略 branch 时按 main 处理；请求体按 `PresenceReport` 校验；省略 scope 映射 root，显式容器 scope/cursor 正确映射到 `DataPresence`；非法结构、重复 editing ID、未注册scope/不属于scope的editing节点返回既有 `bad_request`；无效来源或无权编辑按既有授权错误返回；每actor/graph/branch每秒第3次返回 `rate_limited` 并带 `Retry-After`；合法时以认证 Caller.Actor 写入事件并由图流订阅者收到 E 级 `presence`（无 SSE id、不落库）；`editing:[]` 清空，省略 cursor 清光标；重复报告整份替换；last-seen 超过60秒接收端视为离开
  - `B0504-T5 服务关闭`：有活动图/运行/会话流时调用 `Server.CloseStreams(ctx)`，每条活动流收到一次 `event: shutdown` 后 Flush 并结束；之后建立的新流在升级前返回204；重复、并发调用安全，超时返回原 ctx 错误且不新增错误码
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-10 | R21/K464：同步 `PresenceReport` 的 branch/query、认证actor映射、scope/cursor/editing语义、限流与临时状态边界；新增 `Server.CloseStreams(ctx)` 和T5，明确在HTTP Shutdown前关闭流；本叶排在B.06.10、B.05.01/.02/.03之后，B.02做最终生产接线 | K464关闭请求schema与SSE shutdown接缝缺口；不改变C.06事件载荷/新增错误码 |
| 2026-12-05 | 实施卡白名单加 `internal/api/routes.go`、`internal/api/server.go`（只许追加）；presence 的请求体结构 `PresenceReport` 写进 `B.04.15` §4.2（`B.04-R5`）；四个测试用例写出具体断言；验收 1 改为用 `httptest`（真实启动的联调放在第 ⑫ 片）。状态仍是草稿，随第 ⑦ 片开放改已审 | `P.09` K415 |
