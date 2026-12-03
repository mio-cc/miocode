# E.14.15 执行器接口与 RunCtx

| 项 | 内容 |
|---|---|
| 编号 | E.14.15 |
| 类型 | 实施 |
| 上级 | E.14 exec 执行器 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | E.01 §3–4；C.04.04；E.11.01；E.13.06；E.15.01；P.09 K276 |
| 最后修改 | 2026-12-04 |

## 1. 职责
⑥a 第一叶：让任一节点实现包只 import `engine/exec` 就能声明执行器，并用 `exec/exectest` 独立执行、验证拒权和输出。此叶验收时注册表仍是空的，不需要先写资源节点。

## 2. 不做什么
- 不写节点、NodeDef、运行循环、生产适配器、缓存仓库或时钟。后续顺序：资源 → 工具 → 分支 → 汇合；最后的 `E.14.06` 才交 `engine/exec/builtin` 和四项收录测试，⑥b 最后扩至六项，⑦ 接总组装。
- ⑥b 实现模型调用循环、输出校验、装配与内部摘要；⑥c 管派发、截止唤醒、软取消、冻结快照和事件。M2 才有回放/恢复、人工、升级与子图；不要增加貌似可用的空方法。

## 3. 继承的约束
`E-R1`–`R5`、`E.01-R1`–`R5`、`E.14-R1`–`R4`、INV-02、INV-05、INV-09。签名以 `E.01` §3–4 为唯一依据，本叶不再定义第二个 Executor 或 RunCtx。

## 4. 接口与文件归属
| 根包文件 | 本叶交付 |
|---|---|
| `executor.go` | `Executor`、`Caps`、`EarlyReady`、`Cacheable`（E.01 §3） |
| `runctx.go` | `RunCtx`、`Params`、`ToolOpts`（E.01 §3–4）及下面的 Bind；不持有生产注册表、数据库或密钥 |
| `value.go` | `Input`、`Inputs`、`Value`、`Outputs`；取端口值、到装配值的投影及规范化缓存键 |
| `registry.go` | 实例注册、查找和稳定列举；注册失败不改变已有条目 |
| `errors.go` | 运行失败包装、失败类别提取、能力拒绝哨兵 |
| `exectest/context.go` | 节点测试用上下文：用固定数据及函数替身应答，不用生产 `run` |

本叶新增的辅助签名（下列片段为声明，不是已存在的 Go API）：
```go
// package exec
func NewRegistry() *Registry
func (r *Registry) Register(e Executor) error
func (r *Registry) Lookup(kind string) (Executor, bool)
func (r *Registry) Kinds() []string
func Bind(base RunCtx, e Executor) RunCtx
func (in Inputs) Port(name string) Inputs
func (v Value) AssemblyValue() ctxasm.Value
func Key(kind string, p Params, in Inputs, extra any) (string, bool)
func Fail(class gen.FailureClass, err error) error
func ClassOf(err error) gen.FailureClass
var ErrCapDenied error

// package exectest（以下 exec 类型均指根包）
type Fixture struct {
    RunID string; Loc gen.Loc; Node *graph.Node; Params exec.Params
    Meta map[string]any; View schema.View; Wired map[string]bool
    Providers map[string]bool; Blobs blob.Store
    LLM func(provider, model string) (llm.Client, error)
    ToolLimits map[string]int
    Tool func(id string, opt exec.ToolOpts) (tools.Handle, error)
    Log func(level slog.Level, msg string, kv ...any)
}
func New(ctx context.Context, e exec.Executor, f Fixture) exec.RunCtx
```
依赖核对：`schema.Registry.Snapshot()` 返回 `schema.View`；`blob.Store` 有 `Get/Stat/Put`；`(*llm.Registry).Client(providerName, model string)` 返回 `llm.Client`；`tools.Handle` 有 `Def()` 和 `Call(context.Context, json.RawMessage, bool) (tools.Result, error)`。只用这些现有接口，不构造 `gen.ResourceRef`、`obs.Usage` 等假想类型。

## 5. 值、插口与元数据
`Inputs` 是已排序的连线项切片，不是 `map[string]Value`。普通 `request` 上游发 `[1,2]` 是一个值；两条 `tools` 线才是两项。`Port(name)` 保序过滤，没有匹配返回零项。冻结图的组装者按 E.01 §3 排序、排除未激活项；不拿 `Scope.In` 自带的边 ID 顺序冒充坐标顺序。动态插口 `in[2]` 先于 `in[10]`，缺少 `in[0]` 不重新编号。汇合用 `Slot` 确定列表次序；M1 只输出列表，`shape=dict` 保留编辑但须在冻结预检拒绝。来源用 `From.Node/Port` 与 `EdgeID` 标识。

`Value.Data` 只装 JSON 值，`Ref` 是 `blob.Ref`；`Partial` 表示部分内容。`AssemblyValue()` 复制 `Type/Data/Ref/Taint/TaintSrc/Inherit` 到真实 `ctxasm.Value`；`Slot/From/EdgeID/Partial` 属执行层，不塞进业务 JSON，也不谎称装配类型有这些字段。过滤、透传、缓存不改输入；拷出供下游改动的对象/切片须深拷贝。派生输出污染按输入与工具结果取 OR，来源合并去重；inherit 以相同的输入顺序交 `ctxasm.Carry(values, view)`，不覆盖上游约束（K273）。分支透传完整值；运行层发布派生输出时统一补传播信息，不能用空输出字段给污染降级。

## 6. 行为与边界
1. **注册。** `NewRegistry()` 只建空表。拒绝 nil（含类型化 nil）、空白键、重名、非 `Agent` 声明 `Caps.Model`；不覆盖或批量猜测实现。`Lookup` 未登记返回 `(nil,false)`，`Kinds` 按字典序返回副本。节点定义可先搭图；运行冻结时才查所用键齐不齐，随后逐节点调用 `Validate`，有 error 诊断则不启动（如汇合的 `shape=dict`）；不改编辑态 schema。注册只在组装阶段，发布后只读。依赖方向 `builtin → 具体包 → exec`，`exectest → exec`；根包不 import 它们，具体包不 import `builtin`，不用全局表或 `init`。
2. **两道能力门。** 派发者把注册表实际取出的执行器和本运行的私有 base 交 `Bind`，只把返回的受限上下文交给 `Run`；节点不能替换 base。`Bind` 先检查 kind/声明，再由 base 检查本运行允许的模型或工具。两处拒绝均不得触达真实服务。运行级的工具设施按 `RunID/ExecKey` 绑定：直接调用 Scope 为空，Agent 的每次调用用 `turn/index`；授权目标、actor、幂等账本、池/速率、裁剪、事件 hooks 由组装注入 `tools.Env`，不是节点入参。端点描述按 `ToolRateLimit(id)` 和节点 rate 取正值中的较小者，直接调用按同一有效值限速；`MinRisk` 只能调高，包装句柄的 `Def().Risk` 须与实际授权动作一致；不能满足限制时拒绝发句柄，不假定 `tools.Env` 已自带覆盖字段。`builtin:ws_read` 的 `Seen(ref blob.Ref) bool` 是**本运行**的引用集，不能共享到下一次运行。`Caps.Tools` 或缓存命中均不能代替运行授权；没有安全复用条件就绕过缓存。
3. **四个消费者。** 资源用 `HasProvider` 查冻结的提供方名（不取 client），`View().RoleCard` 查已钉住版本，`Blobs().Get/Put` 读工作区列表、写长提示词；`HasOutput("items")` 判错。工具分别查 `HasOutput("endpoint")` 和 `HasOutput("result")`：只接端点可读 `Handle.Def()`，不 `Call`；同时接才同时给端点和结果。分支读有效 `Params`、`Loc().Scopes` 最近一层轮次及只读 `Meta`，只返回 `yes` 或 `no` 一个键；不写节点状态。汇合只收已激活的有序项；`Outputs` 中缺键才是不激活，值为 JSON null 不是缺键。
4. **提前就绪。** ⑥c 按激活事件到达顺序逐次判定，首次满足条件即截取当前入选集合（first 一项，K 为前 K 项）；先锁定集合再按插口数字给 `Run`，派发等待期间的新到项不混入。`EarlyReady` 是可选接口，不检查节点名。`all` 的回调为 nil；`first`/`k_of_n` 比较 `arrived` 与 1/K；`timeout` 的正 `DeadlineAfter` 由运行层从开始等待起计时，到点重新评估，`expired` 经闭包捕获，再把 `Early(p, expired)` 直接赋给 `sched.ReadyInput.Early`。仍服从 `Judge` 的作用域、失败、全未激活等先决规则。到点尚有 pending 且零项也须能唤醒，由汇合 `Run` 报 `timeout`；无 pending 走普通终态判定。不从 exec 启 goroutine 或 `Sleep`，不在此叶实现四种策略或取消上游。
5. **缓存。** 无 `Cacheable` 或 `ok=false` 就旁路。`Key` 对 `[kind, 有效参数, 有序Inputs, extra]` 做 `graph.Canonical` 再 `graph.HashBytes`；编码失败返回 `("",false)`。`extra` 是该节点可规范化的输出依赖，不放指针地址、密钥或系统时钟。资源须涵盖冻结版本和出口模式；分支须涵盖表达式实际用到的 round/meta；工具仅有效 L0、已授权且同运行约束可复用时参与，含实际工具、解析后的 args、出口模式和裁剪；⑥b 装配需计配方版本和窗口等，Agent 默认不缓存。缓存命中复用完整 Outputs（含激活键、污染与 inherit），不实现 TTL 或持久化。
6. **替身。** `exectest.New` 按 fixture 绑定 base 后走与生产相同的 `Bind`。布尔集合缺项为 false；未配置的 LLM/Tool 闭锁并报错，不回退到全局服务；需要 View/Blobs 的测试显式注入，日志可不接。fixture 只在测试中用：脚本闭包可记录调用序列、参数和错误，父 context 的取消可观察。四个后继包无需另造一套 `RunCtx`。

## 7. 不变量、错误与资源
- 配置、图、输入在一次派发内只读；同一个 kind/参数/连线序列和附加条件得到同一键。根包不读取环境、磁盘、网络，不调用真实时间，不维护运行状态。
- 注册错误属于组装失败（含冲突键），不是节点状态。能力拒绝 `Fail(gen.FailureClassAuthDenied, ErrCapDenied)`；`errors.Is` 能认出哨兵。`Fail(c,nil)` 为 nil；其余包装保留原始 cause（`errors.Is/As`）；`ClassOf` 对已分类错误取外层类别，对取消/截止识别 `cancelled/timeout`，未知非 nil 错误归 `internal`。非法节点参数由对应执行器报 `user_input`；工具/装配的分类错误不得一律改成 `internal`。
- 查表均摊 O(1)，端口过滤 O(连线数)，仅列举时排序。内容按引用传递；做键不下载 blob，不持有后台任务。

## 8. ⑥b 交接（非本叶完成条件）
Agent 通过受限 `LLM` 取得 client；装配只读模型规格和冻结 `schema.View`。需要计数器/摘要器时按 E.01 §4 接 `ctxasm.Counter`、`ctxasm.Summarizer`；`prompt.Env.Base` 从组装处注入。`Packet.Pointers` 为真时的 `ws_read` 注入及结构化 `PointerText`、内部 Agent 摘要、模型及装配事件归 ⑥b（K271、K274）。本叶只保证值的保序投影与能力门，不预建这些适配器或假称已支持流式回放。

### 实施卡
- 要建 / 要改的文件：`engine/exec/executor.go`、`engine/exec/runctx.go`、`engine/exec/value.go`、`engine/exec/registry.go`、`engine/exec/errors.go`、`engine/exec/exectest/context.go`、`engine/exec/registry_test.go`、`engine/exec/value_test.go`、`engine/exec/runctx_test.go`、`engine/exec/errors_test.go`、`engine/exec/exectest/context_test.go`
- 不许碰的文件：白名单外全部，特别是 `engine/exec/builtin/`、具体节点包、`engine/run/`、`engine/sched/`、`engine/schema/`、`engine/tools/`、`schema/`、`gen/`、`tools/depcheck/`。
- 函数签名：实现 `E.01` §3–4 和本文 §4；`exectest.New(ctx context.Context, e exec.Executor, f exectest.Fixture) exec.RunCtx` 只返回受限能力。
- 测试用例：
  - `E1415-T1 空注册与隔离`：registry_test.go；空表、两个实例互不影响，合法 stub 可查，未知缺席，nil/空键/重复项被拒，列举有序且改返回值不改表。
  - `E0301-T11 Caps.Model 限制`：registry_test.go；非 Agent 申请 Model 注册失败且表不变；Agent stub 可注册。承接 E.03.01 的测试，不依赖真实 Agent。
  - `E01-T3 未声明模型能力`：runctx_test.go；base 原本可给 client，未声明的执行器取 LLM 仍为 auth_denied、命中 ErrCapDenied、base 调用计数为零；对照允许的 Agent stub 恰好委托一次。
  - `E1415-T2 有序输入与投影`：value_test.go；已按快照排好的两条 multi、单个列表、稀疏动态插口、JSON null；过滤保序且来源可区分，投影保留 ref/污染/约束，改投影不改输入。
  - `E1415-T3 缓存键`：value_test.go；等价对象键序不同仍相等；分别改一个输入值、条目顺序、有效参数、污染/inherit 或 extra 后键改变；不能编码时禁用缓存。
  - `E1415-T4 运行级工具能力`：runctx_test.go；无 Tools 拒绝且不委托，已声明但本运行不许的工具仍拒绝；允许时记录 id、Scope、风险、限速、裁剪及 Call 的 args/taint。相同工具在两个 fixture 不共享授权与引用集。
  - `E1415-T5 基础节点上下文`：exectest/context_test.go；注入固定位置、元数据、参数、视图、提供方集合、内存 blob 和出口集合，查角色卡、读写内容、分别查询 items/endpoint/result；缺线为假，不拨网络，取消父 ctx 可见。
  - `E1415-T6 可选提前就绪`：runctx_test.go；无能力走普通判定；stub 声明 K=2 时回调对 (1,3)/(2,3) 为假/真；带截止的 stub 到点后对 (0,3) 为真，无真实等待、不 import sched。
  - `E1415-T7 失败分类`：errors_test.go；nil 不制造错误，包装后保留 cause、auth_denied/timeout/cancelled 分类可见，未知错误归 internal。
- 允许使用的依赖：标准库、`gen`、`engine/graph`、`engine/schema`、`engine/blob`、`engine/llm`、`engine/tools`、`engine/ctxasm` 的导出类型/函数；测试和替身可 import `engine/exec`。不加第三方依赖。
- 禁止事项：`G.02.05` 全部；禁止按节点名派发（注册的 INV-05 检查除外）、空实现冒充能力、反向 import 节点包或调度器。
- 完成标志：`G.14`；上述编号在指定文件实跑，`go test -race ./engine/exec/...`、`go run ./tools/depcheck` 通过；不靠后续叶子即可编译，尚无 builtin 或生产节点。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-11-27 | 新建 ⑥a 首叶；按 R24 明列白名单、用例和交接，设计状态已审，不表示代码已实现 | K276 已登记；K277 本轮由主线登记 |
| 2026-12-04 | 状态改为冻结（⑥a `m1-exec-core` 合并提交 `6aa6961`） | `G.02.06-R21` |
