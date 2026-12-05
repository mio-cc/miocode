# E.16.07 运行层生产接线

| 项 | 内容 |
|---|---|
| 编号 | E.16.07 |
| 类型 | 实施 |
| 上级 | E.16 run 运行 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | `E.16.01` §5、`E.14.02.01` §5、`E.14.03` §5、`E.10.09` §4、`E.11.01` §4；`P.09` K407 |
| 最后修改 | 2026-12-05 |

## 1. 职责
把 `engine/run` 已有的按运行建好的内部设施（事件记录、工作区可见性、工具账本、可信包登记）接到进程级的模型服务和工具服务上，让 `E.16.01` 的运行循环可以跑真实的 Agent 和上下文装配节点：
1. `ManagerConfig` 加模型、工具两类服务；`Manager.Start` 按本次运行建 `runDeps` 时填上 `LLM`、`Tool`、`Providers`、`ToolLimits`（现在这三项是空的，所以真实运行拿不到模型，用量恒为 0）。
2. 导出进程级的钩子，供总组装传给 `exec/builtin.NewM1` 里的 `agent.Executor`（`LoadPacket`、`OutputSchema`、`RecordPrompt`、`Seen`、`Counter`）和 `ctxassembly.Executor`（`ResolveModel`、`PublishPacket`），以及 `agent.SummaryAgent`（`Begin`、`RecordPrompt`）。这些钩子从 `exec.RunCtx` 上读到本次运行和执行位置，再用 `run` 包里的内部状态应答。
3. 模型调用的记录：包一层 `llm.Client`，每次真实调用（含重试、修复、换提供方）写一条 `llm.call`，换提供方时写一条 `llm.fallback`（`kind: target`）。这一层就是 `E.14.02.01` §5、`E.14.03` §5 里说的"策略 client"，是 `llm.call` 唯一的写入者；执行器不再自己记账。

## 2. 不做什么
- 不改调度循环的判定、冻结、投影、取消（`E.16.01`、`E.16.06` 已冻结）：本叶子只加文件、只给已有的结构体加字段。唯一的例外是 `loop.go` 里加一个"执行期间的事件交回循环写"的接缝（见 §5 第 1 条和实施卡的说明，`P.09` K409 ①），调度逻辑一行不改。已有测试一条不动。
- 不写价格和预算：`cost_micros` 在 M1 恒为 0（没有价格表，`E.10.03`、`B.04.15` §4.2 的 `Model.priced` 恒为 false）；预算、账本在 M2。
- 不做流式输出事件（`node.chunk`）：`E.14.02.02` 的流式推送留到 M2。
- 不接检查点、恢复、回放。

## 3. 继承的上级约束
`E.01` §3–§4（`RunCtx` 的方法集不扩）、`E.14.15` §6（两道能力门；工具设施按 `RunID`、`ExecKey` 绑定；`Seen` 是本运行的引用集）、`E.14.02.01` §5 第 1 条、`E.14.03` §5（摘要只从子上下文取 client）、`C.06.02` §3、§5.1、§5.2（事件形状）、`E.09.01`（先落库再广播）、`K402`（`llm.call` 写入的同一事务里累计用量）。

## 4. 接口
```go
// engine/run/manager.go：ManagerConfig 加两项（只加字段）
type ManagerConfig struct {
    // …原有字段不变…
    Models Models // 模型服务；nil 时运行里取不到模型（auth_denied）
    Tools  Tools  // 工具服务；nil 时运行里取不到工具（auth_denied）
}

// engine/run/services.go（新建）
// Models 是进程级的模型服务，由总组装提供。就是 llm.Source：调用外层（llm.Wrap）要用它的四个方法
// （多密钥、故障转移要用 ClientWithKey、Keys、Fallbacks）。*llm.Registry 现成满足它。
type Models = llm.Source
type ModelOptions struct {
    Pools    func(target llm.Target) llm.Limiter // 资源池；nil 或返回 nil 表示不限
    Breakers *llm.Breakers
    Keys     *llm.KeyRing
    Now      func() time.Time
    Sleep    func(context.Context, time.Duration) error
    Rand     func() float64
    Counter  ctxasm.Counter  // 装配预算用的计数器；nil 时按字数估算
}
// NewModelService 把注册表和调用外层的依赖放在一起。record 由每次运行按 RunID 提供（见 Runtime）。
func NewModelService(reg Models, o ModelOptions) *ModelService

// Tools 是进程级的工具服务，由总组装提供。
type ToolOptions struct {
    Registry *tools.Registry
    Pool     func(name string) tools.Limiter
    Counter  tools.Counter
    Now      func() time.Time
}
func NewToolService(o ToolOptions) *ToolService

// Runtime 是一次运行的接线：Manager.Start 为每次运行建一个，钩子和 client 都通过它找到本运行的内部状态。
type Runtime struct{ /* 不导出：blobs、runID、本运行的 packetStore、交回事件的通道等 */ }

// execEvent 是执行期间产生、要写进运行流的一条事件（llm.call、llm.fallback、prompt.rendered）。
// 执行 goroutine 不直接写事件：把它交回调度循环，由循环用 E.16.01 的 record 写入（同一事务、先落库再广播）。
type execEvent struct {
    kind    gen.RunEventKind
    loc     *gen.Loc
    data    any                        // gen.DataXxx
    done    chan error                 // 循环写完后的结果；nil 表示不等结果
}

// Executors 返回配置好的 Agent 和上下文装配执行器，交给 exec/builtin.NewM1 收录。
// 同一个 Manager 的所有运行共用这两个执行器（钩子是进程级的，按 rc.RunID() 找到本运行的状态）。
func (m *Manager) Executors() (*agent.Executor, *ctxassembly.Executor, error)

// 以下钩子由本包实现，经 Executors 交出去；签名与执行器要求的一致。
//   agent.Executor.LoadPacket   -> (*Runtime).loadPacket      （按消费者激活边读可信包）
//   agent.Executor.OutputSchema -> 冻结视图上的 TypeSchemaJSON（原始 JSON Schema，K410 ①；直接用 rc.View()，不需要本包状态）
//   agent.Executor.RecordPrompt -> (*Runtime).recordPrompt    （全文写工作区，写 prompt.rendered）
//   agent.Executor.Seen         -> (*Runtime).seen
//   ctxassembly.Executor.ResolveModel -> (*Runtime).resolveModel（只读模型规格，不取 client）
//   ctxassembly.Executor.PublishPacket -> (*Runtime).publishPacket
//   agent.SummaryAgent.Begin / RecordPrompt -> 内部摘要的子执行（E1403-T4 的生产版）
```

## 5. 行为
1. **按运行接线。**`Manager.Start` 在启动事务之后、开始调度之前，为本次运行建 `Runtime`：持有本运行的 `packetStore`、`runBlobs`、`ToolLimits`，以及一条"交回事件"的通道。**执行期间的事件由调度循环写**：执行 goroutine（Agent 调模型、内部摘要、记录提示词）把 `execEvent` 送进通道并等 `done`；调度循环在自己的 `select` 里多收一个 `case`，收到后用 `E.16.01` 的 `record` 写入（和节点状态同一个写入路径：同一事务、序号连续、`K402` 的用量累计），再把结果回给执行 goroutine。循环退出后通道关闭，等待中的执行立刻拿到错误。这样 `record` 仍然只被循环这一个 goroutine 调用，单写者游标和内存用量不会被并发改写（`P.09` K409 ①）。运行结束后 `Runtime` 随 `Run` 一起丢弃。
2. **模型 client。**`RunCtx.LLM(provider, model)` 经 `Models.Client` 取到 client 后，包两层（`llm.Wrap` 的 `Source` 直接用 `Models`）：
   - **调用外层**：`llm.Wrap(llm.Target{Provider, Model}, llm.WrapOpts{…})`（资源池、熔断、重试、换密钥、故障转移，`E.10.09`）。`Hooks.OnCall` 写 `llm.call`，`Hooks.OnFallback` 写 `llm.fallback`（`kind: target`），`Hooks.OnWait` 写 `node.throttled`（S 级，只广播）。
   - **策略 client**：结构化输出的策略降级（`Native → ForcedTool → TextParse`，`E.10.06`）每次降级写一条 `llm.fallback`（`kind: strategy`）。
   每次真实调用恰好一条 `llm.call`：请求和响应写进本运行的工作区，`req_ref`、`resp_ref` 是这两个引用；`usage` 取 `Resp.Usage`；`strategy` 是这一次调用实际用的策略；`latency_ms` 是这一次调用的耗时。事件经第 1 条的通道由循环写入；写失败（包括循环已经退出）让这次调用失败（不能出现"调了模型却没有记录"）。
3. **工具句柄。**`RunCtx.Tool(id, opt)`：先查 `Tools.Registry`，没有这个工具返回 `auth_denied`（不暴露存在性以外的信息）；按 `exec.ToolOpts` 和本运行的限速取有效值，不能满足时拒绝发句柄；然后 `tools.NewHandle(impl, tools.Env{RunID, ExecKey, Scope, Actor, Authz, Ledger, Blobs, Pool, Counter, Trim, Hooks, Now})`。`Env.Actor` 是本次运行的发起者（`StartRequest.By`），`Env.Authz` 是 `ManagerConfig.Authz`，`Env.Ledger` 用 `store.ToolCallRepo`（按运行绑定），`Env.Hooks` 用 `E.16.01` 已有的 `toolRecorder`，`Env.Blobs` 是本运行的 `runBlobs`。
4. **提示词记录。**`recordPrompt`：把渲染好的全文写进本运行的工作区，再写 `prompt.rendered`（`segments` 是 `prompt.Rendered.Sections` 的 `name`、`tokens`、`cache_break`，`ref` 是全文的引用）。写失败则这次执行失败（和 `E.14.02.01` §5 第 1 条一致：`RecordPrompt` 成功后才请求模型）。
5. **模型规格。**`resolveModel`：从模型资源引用里读 `provider`、`model`，查 `Models` 的能力（`llm.Client.Caps()`，取完即弃，不保留 client），返回 `ctxassembly.Model{Caps, Counter, Overhead: 0, InternalAgent: 本运行的摘要器}`。引用不在冻结配置里、取不到能力，都返回 `user_input`。
6. **内部摘要。**`SummaryAgent.Begin(parent)` 用 `newChildRunCtx` 在父执行下面建子执行（`E.14.03` §5），子上下文只拿到模型能力；`RecordPrompt` 同第 4 条。这是 `E1403-T4` 从测试钩子换成生产接线的版本，行为不变。子执行的 `llm.call` 同样经通道由循环写，位置是子执行的位置。
7. **用量累计。**`llm.call` 由 `record` 写入，所以 `K402` 的累计（同一事务里 `Runs().AddUsage`）自动成立。

## 6. 不变量
- `llm.call` 只有一个写入者（本叶子的策略 client）；每次真实调用恰好一条
- `record` 只被调度循环这一个 goroutine 调用：执行 goroutine 的事件一律经通道交回循环（`-race` 下没有数据竞争）
- 另一次运行即使知道同一次调用的请求或响应引用，也读不到内容（`runBlobs` 的可见性）
- `Seen` 是本运行的引用集，两次运行之间不共享

## 7. 错误处理
写事件或写工作区失败：这次模型调用或这次执行失败，类别 `internal`；不出现"调用了但没有记录"。服务没有组装（`Models`、`Tools` 为 nil）：取模型或工具返回 `auth_denied` + `exec.ErrCapDenied`，不 panic。

## 8. 验收标准
1. 用真实的执行器表（资源 → 装配 → Agent）跑通一张直线图：有 `llm.call`、`prompt.rendered`、`ctx.assembled`，终态 `run.status` 的 `cost.tokens` 等于各次调用的输入加输出
2. 工具节点经 `RunCtx.Tool` 调到注册过的工具，`tool.intent`、`tool.call` 落库，账本里有记录
3. 没有组装模型服务时，Agent 节点失败在 `auth_denied`，没有 `llm.call`
4. 内部摘要走子执行，每次调用恰一条 `llm.call`，位置在子执行下

### 实施卡
- 要建 / 要改的文件：`engine/run/services.go`、`engine/run/services_test.go`、`engine/run/manager.go`、`engine/run/loop.go`
- 说明：`engine/run/manager.go` 只许给 `ManagerConfig` 加 `Models`、`Tools` 两个字段，在 `Start` 里建 `Runtime`、填 `runDeps` 的 `LLM`、`Tool`、`Providers`、`ToolLimits`，并加一个 `Executors` 方法；`NewManager` 的检查、已有的方法一行不改。`engine/run/loop.go` 只许加交回事件的接缝，共四处：① `loopDeps` 加一个通道字段（nil 表示没有，行为和现在一样）；② `loop.run` 的两处 `select` 各加一个接收它的 `case`，收到后调用已有的 `record` 写入并把结果回给发送方；③ 循环结束时关闭通道；④ `drain` 里把通道里剩下的事件写失败回给发送方。调度判定、派发、结算、取消的代码一行不改（%s ①）。
- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）；本包的 `run.go`、`start.go`、`snapshot.go`、`control.go`、`cancel.go`、`adapter.go`、`runctx.go`、`projection.go`、`views.go` 和本包已有的测试文件
- 测试用例（都在 `services_test.go` 里，用 `t.Run("E1607-Tn 名称", …)` 起名）：
  - `E1607-T1 真实执行器跑通直线图`：`builtin.NewM1` 收录 `Executors()` 返回的两个执行器，加上资源节点；用 `llm/fake` 的脚本 client 作为模型服务。断言：运行到 `done`；事件流里有 `ctx.assembled`、`prompt.rendered`、`llm.call`；`llm.call` 的 `req_ref`、`resp_ref` 能从本运行的工作区读出请求和响应；终态 `cost.tokens` 等于各次 `usage.in + usage.out` 之和
  - `E1607-T2 模型故障转移的记录`：主提供方的 client 返回 `transient` 错误，`Fallbacks` 指向备用提供方。按 `E.10.09` 的默认重试设置，主提供方的 `llm.call` 数量为 `llm.DefaultRetry.Max`（当前为 3），备用提供方成功调用 1 条；另有一条 `llm.fallback` 且 `kind` 为 `target`；运行仍然 `done`
  - `E1607-T3 工具句柄与记录`：注册一个假工具，经 `RunCtx.Tool` 取句柄并调用。断言：`tool.intent` 在调用之前落库、`tool.call` 在之后；账本里有这次调用；未注册的工具返回 `ErrCapDenied`
  - `E1607-T4 未组装服务`：`ManagerConfig` 不给 `Models`、`Tools`。没有模型服务时本运行不认任何提供方，所以引用模型的资源节点先失败（`user_input`），下游的装配、Agent 以 `upstream_failed` 取消，Agent 走不到取模型那一步；事件流里没有 `llm.call`（K410 ③）。另在这个用例里直接断言：没有模型服务时 `RunCtx.LLM` 返回 `auth_denied` 且命中 `exec.ErrCapDenied`
  - `E1607-T5 内部摘要的子执行`：装配溢出触发内部摘要。断言：摘要的 `llm.call` 位置在子执行下，父执行下没有；每次调用恰一条
  - `E1607-T6 写记录失败`：事件存储返回错误时，模型调用失败、没有"调了模型却没有记录"的情况；循环已经退出后还在等结果的事件写入请求，拿到的是错误而不是永远等下去
  - `E1607-T7 事件由循环写入`：三个 Agent 节点并行执行、各调一次模型。断言：三条 `llm.call` 的序号连续、各不相同；终态 `cost.tokens` 等于三次之和；`go test -race` 没有数据竞争
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部；不改已有测试
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-05 | 新建：运行层生产接线。⑥c 交付的 `engine/run` 里，按运行建的设施（事件记录、工作区、工具账本、可信包）都是包内不导出的，`Manager.Start` 也没有给 `runDeps` 注入模型和工具服务，真实运行拿不到模型；Agent 和装配执行器的钩子是进程级的，要有人把两头接起来 | ``P.09` K407` |
| 2026-12-05 | 实施中发现文档和代码对不上（沟通.md Q27）：① `llm.call` 不能从执行 goroutine 直接写（`record` 只能由调度循环调用），改为经通道交回循环写，`loop.go` 加进白名单（只加接缝的四处），新增 `E1607-T7`；② `Models` 改成 `llm.Source`（调用外层要多密钥、故障转移的方法）。接口、事件形状、用例编号不变 | `P.09` K409 |
| 2026-12-05 | 沟通.md Q28、Q29：`OutputSchema` 改用 `E.03.01` 新加的 `TypeSchemaJSON`（原始 JSON Schema）；`E1607-T4` 的断言改成实际会发生的情况，并补一条对 `RunCtx.LLM` 的直接断言。用例编号不变 | `P.09` K410 ①、③ |
| 2026-12-06 | 沟通.md Q36：`E1607-T2` 按 `E.10.09` 默认重试语义验收：主提供方的 `llm.call` 数量为 `llm.DefaultRetry.Max`（当前为 3），备用提供方成功调用 1 条，另有一条 `llm.fallback(kind: target)`；不扩展 `ModelOptions` 的 `Retry` 字段，不改 `engine/llm` | `P.09` K418 |
