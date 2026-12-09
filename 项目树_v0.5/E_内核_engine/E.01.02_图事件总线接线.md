# E.01.02 图事件总线接线

| 项 | 内容 |
|---|---|
| 编号 | E.01.02 |
| 类型 | 实施 |
| 上级 | E 内核 engine/ |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | E.01、E.01.01、E.05.01、E.05.04、C.06.03、P.09 K461 |
| 最后修改 | 2026-12-09 |

## 1. 职责

将生产 Op 流水线在事务提交后的图事件接入按图和分支隔离的实时总线，保留旧 Bus 兼容性，为产品图流提供明确的分支路由上下文。

## 2. 不做什么

- 不改变 gen.GraphEvent 信封、事件 kind/data、Op 种类、序号或事务语义。
- 不修改冻结 E.09.01 的 obs.Hub、Writer、EventStore；不把图事件塞进 run/session 事件表。
- 不持久化额外图事件日志，不实现历史补发、presence 生命周期、鉴权或 HTTP/SSE。
- 不修改冻结 E.01.01/E.05.01/E.05.04 设计正文；本独立叶只授权列明的兼容实现增量。

## 3. 继承的上级约束

E.01 包依赖方向、INV-08、INV-17、INV-19、C.06.03-R1–R4、E.05.01 提交后发布、G.02.05、G.14。

## 4. 接口

`engine/op/pipeline.go` 给 Options 增加可选 GraphBus 字段，保留原 Bus 接口/字段不变：

```go
type GraphBus interface {
    PublishGraph(graphID, branch string, evs []gen.GraphEvent)
}
// Options 增加：GraphBus GraphBus
```

在 `engine/op/graphbus.go` 定义内部统一发布辅助函数。普通提交和拖动合并的 post 均调用它：有 GraphBus 时仅调用 PublishGraph；否则调用既有 Bus.Publish；二者均 nil 时不发布。不得双发同一批事件。

新建 `engine/graphhub.go`，只使用标准库和 gen：

```go
type GraphHub struct { /* 私有、并发安全 */ }
type GraphSub struct {
    C <-chan gen.GraphEvent
    // 其余私有
}
func NewGraphHub(buffer int) *GraphHub
func (h *GraphHub) Subscribe(graphID, branch string) *GraphSub
func (h *GraphHub) PublishGraph(graphID, branch string, evs []gen.GraphEvent)
func (h *GraphHub) Close()
func (s *GraphSub) Close()
func (s *GraphSub) Lagged() bool
func (e *Engine) GraphEvents() *GraphHub
```

GraphHub 实现 op.GraphBus；订阅键为 `(graphID, branch)`。不从 event.Data 推断分支：DataOpCoalesced、DataValidate 和信封都不带 branch，必须由提交时的 Batch 上下文传入。

## 5. 数据结构

每个订阅独立有界 channel，默认1024（NewGraphHub参数≤0）；按二元订阅键维护订阅集合。GraphSub.Lagged 用并发安全标记；广播事件及其 Data/可选指针采用只读副本语义，发布者在返回后修改输入切片或Data不得影响已排队事件。

## 6. 行为

1. Engine.New 在组装 Op 流水线前创建 GraphHub(1024)，以 Options.GraphBus 接入；Engine.GraphEvents 返回该实例。旧 obs.Hub 仍承载运行与会话。
2. 普通提交的 post 与 coalesce 的 post 都传入 b.GraphID、b.Branch、同一批原始事件。仍在 Repo.Tx 成功返回后发布；验证、持久化或事务失败不能发任何图事件。保持原 cachePut、Runs.GraphChanged 的顺序与语义。
3. 普通提交每个已持久化 Op 对应一条 op.applied（seq=版本），随后原有validate（seq=0）；合并路径保留op.coalesced（原版本不变）和原有条件validate。不得把validate排除出实时分发，也不得给E级事件分配序号或落库。
4. 同一图/分支内按调用顺序将批内事件入队；不能按 seq 去重或比较大小过滤，因为coalesced可与前次applied的seq相等，validate始终0。同图其他分支、其他图的订阅者不收到该批。
5. PublishGraph 不阻塞等待订阅者消费，不为每次广播启动goroutine。某订阅缓冲满时仅移除该订阅、标Lagged并关闭channel；其他订阅继续。Close与发布并发不能panic；取消后无新事件入队，缓冲中已入队项可被读取后耗尽。
6. GraphHub.Close 幂等地关闭全部订阅；关闭后Subscribe得到已关闭的订阅且Lagged=false，Publish不再入队。GraphSub.Close幂等，仅取消自身，正常取消不标Lagged；最后一个订阅离开后删除空集合。
7. Engine.Close 在其现有关闭路径中确保GraphHub关闭，即使等待运行退出返回错误也不得遗留图订阅；不改变Store/Blobs所有权，不吞现有Shutdown错误。
8. presence未来由产品服务用同一PublishGraph入口发E级事件，本叶不创建presence事件或计时器。

## 7. 不变量

- 生产事件携带路由上下文但不改变线协议。
- 原Bus的用户和测试替身无需新增方法；GraphBus优先时不双播。
- 事务失败无事件，提交后才发布；同版本合并事件和seq0事件均保留。
- 慢订阅者不能阻塞Op提交或影响其他订阅。

## 8. 错误处理

发布接口不新增错误；原Op/事务错误原样返回。订阅缓冲溢出通过Lagged表示，交产品/SSE层转resync；生命周期关闭不误标溢出。

## 9. 性能与资源

有界内存、每订阅至多1024事件，无新后台goroutine、定时器或存储。GraphHub锁只保护订阅集合和非阻塞入队。

## 10. 验收标准

1. 生产Engine执行已提交Op后可从对应图/分支订阅收到原事件；失败提交无事件。
2. 主分支与其他分支、其他图隔离；coalesced同版本和validate seq0未丢。
3. 旧Bus fallback可用，双接口配置只向新GraphBus发布一次。
4. 慢消费者被隔离、Close幂等并发安全，Engine关闭释放全部图订阅。

### 实施卡

- 要建 / 要改的文件：`engine/engine.go`、`engine/engine_test.go`、`engine/graphhub.go`、`engine/graphhub_test.go`、`engine/op/pipeline.go`、`engine/op/coalesce.go`、`engine/op/graphbus.go`、`engine/op/graphbus_test.go`。
- 不许碰的文件：`schema/`、`gen/`、`engine/obs/`、`engine/store/`、`internal/`、`cmd/`、`web/`、其他包的实现文件；不修改旧Bus签名、事件schema或冻结设计。
- 函数签名：按本叶§4；两处post经同一辅助发布函数传完整graphID/branch上下文。
- 测试用例：
  - `E0102-T1 生产提交接线`：真实Engine+memstore提交一个合法Op后订阅收到applied与validate；事务提交注入失败后无图事件、持久状态不变，旧Engine其他出口可用。
  - `E0102-T2 分支和同版本事件`：同图两分支、其他图隔离；applied后coalesced使用相同seq仍完整收到；validate seq0保留，批内顺序不变。
  - `E0102-T3 旧Bus兼容`：只有旧Bus时仍收原事件；同时有GraphBus和旧Bus时仅新接口接一批，普通与coalesce路径一致；nil接口保持旧行为。
  - `E0102-T4 背压与生命周期`：有界溢出只关闭慢订阅并标Lagged，快订阅继续；并发Publish/Close无panic或泄漏；hub/engine关闭后全部订阅结束，正常取消不标Lagged；输入可变字节修改不污染排队事件。
- 允许使用的依赖：标准库、gen和既有engine公开测试能力；不新增依赖，不修改依赖方向。
- 禁止事项：G.02.05全部；不改obs/store/协议，不放宽旧测试，不调用真实模型API，不改工具。
- 完成标志：G.14全部条件；`go run ./tools/relay check E.01.02` 全部通过。

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 新建已审图事件生产接线叶，兼容新增GraphBus及独立按图/分支GraphHub | P.09 K461；旧Bus和事件信封不能表达分支上下文 |
