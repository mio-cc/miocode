# B.05.01 订阅中心

| 项 | 内容 |
|---|---|
| 编号 | B.05.01 |
| 类型 | 实施 |
| 上级 | B.05 SSE 事件流 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 引09 |
| 最后修改 | 2026-12-10 |

## 1. 职责
订阅中心：为运行流与会话流建在内核广播中心 `obs.Hub`（`E.09.01`）之上，把事件分发给订阅者，并负责补发历史事件（`B.05.02`）和把事件编码成 SSE 帧（`B.05.03`）。图协同流的历史与实时事件由 `B.06.10` 提供给 `B.05.04` 适配；本 Center 不依赖 `engine` 根包或产品层。

## 2. 不做什么
- 不自己保存订阅关系以外的运行状态；不读写事件存储以外的数据

## 3. 继承的上级约束
`B.05-R1`、`E.09.01`。内核已经把"按流分发、缓冲满就断开"做在 `engine/obs` 里了：`obs.Hub`（`Subscribe(key) *Sub`、`Publish(key, ev)`、`Sub.Lagged()`），流的名片是 `obs.StreamKey{Kind, ID}`（`Kind` 取 `obs.StreamRun`、`obs.StreamSession`）。本叶子不再造一套 hub，只在它外面加 SSE 需要的东西。

## 4. 接口
```go
// Center 把 obs.Hub 的实时事件和存储里的历史事件接成一个 SSE 帧的流。
type Center struct{ /* bus、events、日志；每个订阅者一个 goroutine */ }
func NewCenter(bus *obs.Hub, events store.EventRepo, log *slog.Logger) *Center
// Shutdown 幂等关闭服务级订阅：拒绝新订阅，以独立控制信号通知现有订阅结束，并等待其释放。
func (c *Center) Shutdown(ctx context.Context) error
// Subscribe 订阅一条运行或会话流：先向 bus 订阅实时事件（缓冲住），再按 since 补发历史（B.05.02），然后持续产出帧。图协同流由 B.05.04 使用 B.06.10 的图事件产品接口。
// since < 0 表示只要实时事件。
func (c *Center) Subscribe(ctx context.Context, key obs.StreamKey, since int64) (*Sub, error)
type Sub struct {
    C      <-chan Frame // 关闭表示订阅结束（对端断开、服务关闭或被断开）
    Lagged func() bool  // 实时事件缓冲满了、被 bus 断开：调用方应发 resync（B.05.02 第 3 步）
    Close  func()
    Stop   <-chan struct{} // 服务关闭的独立控制信号，不占用可能已满的普通事件队列
}
// Frame 是一帧 SSE：Comment 不为空时是注释帧（心跳）；否则 Event 是事件名、ID 是续传用的序号、Data 是事件 JSON。
type Frame struct { ID int64; Event string; Data []byte; Comment string }
```

## 5. 行为
- 订阅按需建立：`Subscribe` 时向 `bus` 订阅这条流；最后一个订阅者离开后不再保留任何东西（`obs.Hub` 的订阅者表里没有这条流了）。
- 每个订阅者一个有界 channel（`obs.NewHub(1024)`）；分发时不阻塞：channel 满了 `obs.Hub` 就断开这个订阅者并标记 `Lagged`（让它自己重连补发），不拖慢其他订阅者（`引09` §3.5）。
- 帧编码（事件名、`id:`、`data:`）按帧做，不在多个订阅者之间共享可变状态。
- `Shutdown(ctx)` 首次调用原子地进入 closing，拒绝新 `Subscribe`，并通过 `Sub.Stop` 通知所有活动订阅；停止信号独立于普通事件队列，队列满或订阅者不读取时也必须可达。重复/并发调用幂等，不重复关闭 channel、不死锁；等待订阅释放受 ctx 限制并返回原超时错误。关闭开始后不再向订阅者投递普通帧。

## 6. 不变量
- 一个慢订阅者不影响其他订阅者的延迟

## 7. 错误处理
无。

## 8. 验收标准
1. 100 个订阅者同时接收 1 万条事件，全部按序收到
2. 一个订阅者不读，被断开，其他人不受影响
3. 没有订阅者的流不保留订阅关系

### 实施卡
- 要建 / 要改的文件：`internal/sse/center.go`、`internal/sse/hub.go`、`internal/sse/center_test.go`
- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例：
  - `B0501-T1 广播`：100 个订阅者同时订阅同一条运行流，`obs.Hub.Publish` 依次发 1 万条事件，每个订阅者都按序收到全部 1 万条
  - `B0501-T2 慢订阅者`：一个订阅者不读，缓冲满了之后它的 `Sub.C` 关闭、`Lagged()` 为真；其他订阅者照常收到后面的事件
  - `B0501-T3 生命周期`：最后一个订阅者离开后，`obs.Hub` 里这条流的订阅者表为空；`Close` 之后不再收到帧
  - `B0501-T4 服务关闭`：有多个活动订阅（包含一个满队列/不读订阅者）时并发、重复调用 `Shutdown`；停止信号均可独立到达，普通帧不再投递，所有订阅释放，无 panic/死锁；ctx 超时返回 `context.DeadlineExceeded`，不留后台 goroutine
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-10 | K464-R21：增加服务级 `Center.Shutdown(ctx)` 与独立 `Sub.Stop` 控制信号；明确关闭拒绝新 run/session 订阅、并发/重复调用幂等、限时等待和慢订阅不阻塞 | B.01/B.05.03要求进程关闭时SSE先发送shutdown帧；K464核查发现现有卡只有单订阅Close |
| 2026-12-05 | 接口对齐代码：订阅中心建在 `E.09.01` 的 `obs.Hub` 之上，流的名片改用 `obs.StreamKey`，不再自定义 hub；`Sub` 加 `Lagged`；三个测试用例写出具体断言。原来写的 `store.StreamKey` 不存在。状态仍是草稿，随第 ⑦ 片开放改已审 | `P.09` K406 ③ |
