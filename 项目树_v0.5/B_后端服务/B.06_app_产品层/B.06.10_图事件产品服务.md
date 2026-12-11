# B.06.10 图事件产品服务

| 项 | 内容 |
|---|---|
| 编号 | B.06.10 |
| 类型 | 实施 |
| 上级 | B.06 app 产品层 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | `B.06-R1`–`R4`、`B.06.00`、`E.01.02`、`B.04.15`、`B.05.04`、`C.06.03`、`P.09` K461/K463/K464 |
| 最后修改 | 2026-12-11 |

## 1. 职责

为 HTTP/SSE 提供按 `(graphID, branch)` 隔离的图事件来源：从 `Engine.OpenGraph` 取得同一截点的历史 OpRecord 与实时订阅，把历史投影为既有 `op.applied`/`op.coalesced`；并作为 presence 的产品入口，完成校验、限流后经同一 GraphHub 发布 E 级 `presence`。

## 2. 不做什么

- 不实现 HTTP 路由、SSE 写出、`event: shutdown`、`Last-Event-ID` 解析（`B.05.01`–`B.05.04`）；不做生产启动接线（`B.02`）。
- 不改 `schema/`、`gen/`、事件 kind/data、错误码、Op 种类；不改 `engine/**`、`engine/obs`、`engine/store`；不修改 E.01.02 公开接口。
- 不落库 presence、不给 presence 分配 SSE id、不在服务端回放旧 presence、不维护服务端 presence TTL 状态（TTL 由接收端执行）。
- 不访问 `engine/op` 或存储的私有实现；只使用 `engine.Engine` 公开方法与 E.01.02 导出的 `GraphHub`/`GraphSub`。

## 3. 继承的上级约束

`B.06-R1`–`R4`、`B-R2`、INV-09、`C.06.03-R1`–`R4`、`E.01.02` §4/§6.9–12、`B.04.15` §4.2、`B.05.04` §5/§7、`G.02.05`、`G.14`。

## 4. 接口

新建子包 `internal/app/graphevents`，业务逻辑全部在此；`internal/app/app.go` 只做组装与别名导出（`B.06-R3`），API 不直接 import 子包。

```go
// internal/app/graphevents/service.go
type Options struct {
    Now        func() time.Time // App 已选时钟；测试注入虚拟时钟
    RatePerSec int              // 缺省 2
}
type Stream struct {
    Head    int64
    History []gen.GraphEvent    // 已投影，按版本升序
    Live    <-chan gen.GraphEvent
    TooFar  bool                // true 时 History 为空，上层发 resync 后关闭
    // 私有
}
func (s *Stream) Lagged() bool
func (s *Stream) Close()      // 幂等

type Service interface {
    Open(ctx context.Context, actor gen.Actor, graphID, branch string, from int64) (*Stream, error)
    Presence(ctx context.Context, actor gen.Actor, graphID, branch string, r gen.PresenceReport) error
    Close() // 幂等；关闭全部由本服务打开的 Stream
}
func New(e *engine.Engine, o Options) Service

var (
    ErrNotFound    = errors.New("graphevents: graph or branch not found")
    ErrInvalid     = errors.New("graphevents: invalid presence report")
    ErrForbidden   = errors.New("graphevents: forbidden")
    ErrClosed      = errors.New("graphevents: service closed")
)
type RateLimitedError struct{ RetryAfter time.Duration }
```

```go
// internal/app/app.go
type GraphEventStream = graphevents.Stream
type GraphEventService = graphevents.Service
func (a *App) GraphEvents() GraphEventService
var ErrGraphEventsNotFound = graphevents.ErrNotFound
var ErrGraphEventsInvalid = graphevents.ErrInvalid
var ErrGraphEventsForbidden = graphevents.ErrForbidden
type GraphEventsRateLimited = graphevents.RateLimitedError
```

`actor` 由 API 从认证 `Caller.Actor` 传入；本服务不从请求体读取 actor。`branch` 空串按 `main`。

**领取前核对（阻塞条件）**：实施者先确认代码 main 已含 E.01.02 的 `Engine.OpenGraph`、`Engine.GraphEvents().PublishGraph`，以及 `engine.Engine` 公开的图读取与授权检查方法（用于 §6.1 的存在性、scope/editing 归属与 `graph.read` 判定）。任一缺失或签名与 E.01.02 §4 不符：停止，按 `G.02.03` 写上报单，不在本叶自行新增内核接口或读取私有字段。

## 5. 数据结构

- 限流状态：内存表 `map[(actor.instance_id|actor.kind, graphID, branch)]` → 最近一秒内的接受时间戳（至多 2 个）。条目在 1 秒窗口外且下次清扫时删除；不落库、不起后台 goroutine 或定时器（在 Presence 调用时顺带清扫）。
- Stream 内部持有 `*engine.GraphSub`；`Live` 直接暴露其 channel。

## 6. 行为

1. **公共校验**（Open 与 Presence 共用）：graphID 非空且为合法 ULID；branch 缺省 main；图与分支不存在返回包装 `ErrNotFound`；调用者对该图无 `graph.read` 返回 `ErrForbidden`。授权使用与其他操作相同的内核授权路径（`B-R2`），不在产品层另建规则。
2. **Open**：调用 `Engine.OpenGraph(ctx, graphID, branch, from)`，from 语义完全沿用 E.01.02 §6.10（-1 仅实时、0 从首版、正值含同版本边界、超前按 head、落后 >5000 → TooFar）。from < -1 返回 `ErrInvalid`。OpenGraph 失败时不留订阅，原错误映射后返回，ctx 错误原样保留。
3. **历史投影**：from>0 时版本等于 from 的边界记录投影为既有 `op.coalesced`（seq 与 op_id 同记录，`to` 为该记录持久化后的完整 payload）；其余记录投影为 `op.applied`（seq=版本）。不合成 validate、不新增事件 kind；投影结果用冻结 `C.06.03` schema 可校验。from=0 或 -1 时没有边界记录。
4. **实时**：Live 原样转交 GraphSub 事件，不按 seq 去重或过滤（同版本 coalesced 与 seq=0 的 validate/presence 都保留）。GraphSub 溢出时 `Lagged()=true`、channel 关闭，由 SSE 层转 resync；正常 Close 不标 Lagged。
5. **Presence 校验**：`PresenceReport` 按 `B.04.15` §4.2：editing 必填、元素为合法 ULID 且不重复；scope 省略为 `root`，非 root 时必须是该分支当前图中存在的容器节点；每个 editing 节点必须属于该 scope 的直接节点集合；cursor 可选 `{x,y}`。结构或归属不符返回 `ErrInvalid`。
6. **限流**：校验通过后检查 `(actor, graph, branch)` 1 秒窗口，已接受 2 次时返回 `*RateLimitedError`，RetryAfter 为距最早一次满 1 秒的剩余时长（向上取整到秒，至少 1 秒）。被拒请求不计入窗口、不发布。
7. **发布**：组装 `DataPresence{actor: 调用者 actor, scope, editing, cursor}`，作为 E 级 `presence` 事件（seq=0）经 `GraphEvents().PublishGraph(graphID, branch, ...)` 发布；每份报告是该 actor 的完整当前状态：`editing:[]` 清空，省略 cursor 清除光标。不落库、不写 EventStore、不产生 SSE id。
8. **TTL**：服务端不保存 presence 状态、不回放；接收端以最后一次收到该 actor presence 起 60 秒无更新即移除展示（`B.05.04` §5）。本叶测试通过虚拟时钟与测试接收端验证该约定。
9. **生命周期**：Service.Close 幂等，关闭由它打开、尚未关闭的全部 Stream；关闭后 Open 与 Presence 返回同时包装 `ErrClosed` 与 `context.Canceled` 的错误，不打开订阅、不发布（不新增 HTTP 错误码，上层按 `B.05.04` 关闭期规则在升级前 204）。Engine 关闭时 GraphHub 关闭会结束 Live，不误标 Lagged。

## 7. 不变量

- 历史与实时来自同一截点，无重复无空洞；不同 graph/branch 互不可见。
- presence 的 actor 只来自认证调用者；不落库、无 SSE id。
- 每 actor/graph/branch 每秒最多 2 次成功发布。
- 本服务不持有后台 goroutine 或定时器；关闭后无残留订阅。

## 8. 错误处理

仅使用 §4 的哨兵与 `RateLimitedError`，均可用 `errors.Is/As` 判定；HTTP 映射（404/`bad_request`/`forbidden`/`rate_limited`+`Retry-After`/204）由 `B.05.04` 负责。存储或内核其他错误带上下文原样包装，不归为参数错误。

## 9. 性能与资源

历史至多 5001 条（E.01.02）；限流表按调用清扫，内存与活跃 actor 数成正比；不调用模型、不联网。

## 10. 验收标准

1. Open 历史投影与实时衔接正确，branch 隔离，TooFar/Lagged 可判定。
2. Presence 校验、认证 actor、限流、发布语义符合 §6.5–6.8。
3. 关闭释放全部订阅；全部测试只用 memstore、虚拟时钟和 fake，不调用真实模型 API、不用 sleep 猜顺序。

### 实施卡

- 要建 / 要改的文件：`internal/app/app.go`、`internal/app/app_test.go`、`internal/app/graphevents/service.go`、`internal/app/graphevents/project.go`、`internal/app/graphevents/presence.go`、`internal/app/graphevents/service_test.go`。
- 不许碰的文件：`schema/`、`gen/`、`engine/`（含 `engine/op`、`engine/obs`、`engine/store`）、`internal/api/`、`cmd/`、`web/`、其他包的实现文件；不改冻结设计正文。
- 函数签名：以本叶 §4 为准。
- 测试用例：
  - `B0610-T1 图与分支`：缺省 branch=main；不存在的图/分支返回 ErrNotFound；from<-1 返回 ErrInvalid。
  - `B0610-T2 权限`：无 graph.read 的调用者 Open 与 Presence 均返回 ErrForbidden，且不发布、不留订阅。
  - `B0610-T3 认证 actor`：发布事件的 actor 等于传入调用者，与报告内容无关。
  - `B0610-T4 scope 与 editing`：省略 scope→root；非容器/不存在 scope、不属于 scope 直接节点的 editing、重复或非法 ULID 返回 ErrInvalid。
  - `B0610-T5 映射`：PresenceReport→DataPresence 字段正确；`editing:[]`、省略 cursor 的整份替换语义；事件用冻结 C.06.03 schema 校验，seq=0。
  - `B0610-T6 限流`：虚拟时钟下同 actor/graph/branch 1 秒内第 3 次返回 RateLimitedError 且 RetryAfter≥1s；不同 actor、图或分支互不影响；窗口过后恢复；被拒不发布。
  - `B0610-T7 TTL 约定`：测试接收端按最后一次 presence 计时，虚拟时钟推进 60 秒无更新判为离开，期间新报告重置计时；服务端无残留状态可回放。
  - `B0610-T8 历史投影`：from=0 全部为 op.applied；from>0 的边界记录为 op.coalesced 且 to 为最新持久 payload；顺序按版本升序。
  - `B0610-T9 coalesced 完整 payload`：拖动合并后重连，边界事件携带完整 `to`，op_id 与原记录一致。
  - `B0610-T10 实时隔离`：另一分支、另一图的提交与 presence 不进入本 Stream；同版本 coalesced 与 seq=0 事件不被过滤。
  - `B0610-T11 重连边界`：受控并发提交下 History 与 Live 拼接无重复无遗漏；落后 >5000 返回 TooFar 且 History 为空。
  - `B0610-T12 生命周期`：Service.Close 幂等并关闭全部 Stream；Stream.Close 幂等不标 Lagged；慢消费者溢出标 Lagged；Engine 关闭后 Live 结束；无 goroutine 泄漏。
- 允许使用的依赖：标准库、仓库已有依赖及 engine/gen 公开接口；不新增依赖。
- 禁止事项：G.02.05 全部；不改契约、不放宽既有测试、不调用真实模型 API。
- 完成标志：G.14 全部条件；`go run ./tools/relay check B.06.10` 全部通过。

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-11 | 新建已审叶：OpenGraph 历史投影与实时、branch 隔离、presence 认证 actor/权限/scope/editing 校验、每秒 2 次限流、接收端 60 秒 TTL、生命周期与 T1–T12；E.01.02 公开接口未合入 main 时按 §4 阻塞条件上报 | P.09 K461/K463/K464 |
