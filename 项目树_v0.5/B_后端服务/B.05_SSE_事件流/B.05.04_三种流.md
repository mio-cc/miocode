# B.05.04 三种流

| 项 | 内容 |
|---|---|
| 编号 | B.05.04 |
| 类型 | 实施 |
| 上级 | B.05 SSE 事件流 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 引09 |
| 最后修改 | 2026-12-05 |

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
| 会话流 | `GET /api/v1/sessions/{id}/stream?since=<seq>` | `C.06.04` 全部事件 | 会话存在 |

## 5. 行为
- 运行结束后，运行流在补发完所有事件并发出终态 `run.status` 后 5 秒关闭（前端不必再连）。
- 图协同流的 `presence`：浏览器通过 `POST /api/v1/graphs/{id}/presence` 上报（请求体 `PresenceReport`，见 `B.04.15` §4.2；每秒最多 2 次），服务端转为 E 级事件广播；60 秒没有上报视为离开。
- 一个浏览器标签页通常同时连 3 条流（当前会话、当前图、当前运行）；浏览器对同源 HTTP/1.1 连接数有上限（6 条），所以切换运行时前端必须关闭旧的运行流（`W.04.02`）。

## 6. 不变量
- 每条流只包含自己 C 文档里登记的事件

## 7. 错误处理
资源不存在：404（在升级为 SSE 之前返回）。

## 8. 验收标准
1. 三条流各自的端到端测试（用 `httptest` 起路由；真实启动 `anydoor` 的联调在第 ⑫ 片 `W.12` 的端到端测试里做）
2. 运行结束后流自动关闭
3. presence 超时离开

### 实施卡
- 要建 / 要改的文件：`internal/api/streams.go`、`internal/api/presence.go`、`internal/api/streams_test.go`、`internal/api/routes.go`、`internal/api/server.go`
- 说明：`internal/api/routes.go` 只许追加本叶子的路由（三条流和 presence 各一行）；`internal/api/server.go` 只许给 `Deps` 追加本叶子要用的依赖字段（事件中心、运行和图、会话的存在性检查）和它的缺省值、检查，已有的一个都不改（`P.09` K415）。
- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例：
  - `B0504-T1 运行流`：用 `httptest` 起路由，订阅运行流，收到 `run.created`、`node.state`、终态 `run.status` 后连接在 5 秒内被服务端关闭；`Last-Event-ID` 续传收到错过的事件
  - `B0504-T2 图协同流`：提交一个 Op 后订阅者收到 `op.applied`，事件的 `id` 是图版本号
  - `B0504-T3 会话流`：修改会话后订阅者收到 `session.updated`；不存在的会话在升级为 SSE 之前返回 404
  - `B0504-T4 presence`：`POST /graphs/{id}/presence` 的请求体按 `PresenceReport`（`B.04.15` §4.2）校验，非法返回 400；合法时图协同流的订阅者收到 `presence` 事件（E 级，不落库）；60 秒没有上报视为离开
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-05 | 实施卡白名单加 `internal/api/routes.go`、`internal/api/server.go`（只许追加）；presence 的请求体结构 `PresenceReport` 写进 `B.04.15` §4.2（`B.04-R5`）；四个测试用例写出具体断言；验收 1 改为用 `httptest`（真实启动的联调放在第 ⑫ 片）。状态仍是草稿，随第 ⑦ 片开放改已审 | `P.09` K415 |
