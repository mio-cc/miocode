# E.01 内核总则

| 项 | 内容 |
|---|---|
| 编号 | E.01 |
| 类型 | 规范 |
| 上级 | E 内核 engine/ |
| 下级 | 无 |
| 状态 | 草稿 |
| 素材 | 引01, 引03§4 |
| 最后修改 | 2026-12-09 |

> 本文是内核核心接口的**唯一定义**（`P.09` K2）。`引01` §2、`引03` §4、`引_关键决定` 里的三个版本不再使用。

## 1. 包依赖方向
```
                      engine.Engine（engine/engine.go：组装入口）
                                   │
        ┌────────────── run ──────────────┬────────── orch
        │            /   |   \            │         /    \
      sched      exec/*  authz  ext       │       op    tools
        │      /  |   \     \    \        │        |       |
       obs  ctxasm llm tools  schema ◄────┘     schema   mcp
                |          |      |                 |
              schema      blob  graph ◄─────────── graph
                 \                /
                  ────── gen ─────
       store（只依赖 gen）     blob（只依赖标准库）
```
| 包 | 可以 import | 不可以 import |
|---|---|---|
| `graph` | `gen` | 其他所有 engine 包 |
| `schema` | `gen`、`graph` | `op`、`run`、`exec`… |
| `op` | `gen`、`graph`、`schema`、`authz` | `run`、`exec`、`store`（通过接口使用） |
| `authz` | `gen`、`graph` | `op`、`run` |
| `store`、`store/*` | `gen` | 其他 engine 包 |
| `blob` | 标准库 | 全部 engine 包 |
| `obs` | `gen` | `run`、`exec` |
| `llm`、`llm/*` | `gen`、`obs` | `exec`、`run` |
| `tools`、`tools/builtin/*` | `gen`、`blob`、`obs`、`authz` | `exec`、`run` |
| `mcp` | `gen`、`tools` | `exec`、`run` |
| `ctxasm` | `gen`、`schema`、`blob`、`llm`（只用计数接口） | `exec`、`run` |
| `exec`、`exec/*` | `gen`、`graph`、`schema`、`ctxasm`、`llm`、`llm/structured`（输出校验）、`tools` 的接口、`obs`、`blob`（只用已落地的导出类型） | `run`、`sched`、`store` |
| `sched` | `gen`、`graph`、`obs`、`exec` 的接口 | `exec` 的实现、`run` |
| `run` | 以上全部（除 `orch`） | `internal/**` |
| `orch` | `gen`、`graph`、`op`、`schema`、`authz`、`tools`、`exec`（接口） | `run` 的实现细节 |
| 全部 | — | `internal/**`、`cmd/**`；`net/http`（`llm/*`、`tools/builtin/http`、`tools/builtin/fetch`、`mcp` 例外） |

机器可读版是 `tools/depcheck/rules.yaml`（`G.03.01` §5.3）：上表改了，规则文件同一批改。

⑥a 不放开任何 import。⑥b 按 K276 在 `G.03.01` 走 R21：只给 `engine/exec/**` 加精确的 `engine/llm/structured`，不放开其他 llm 子包。

## 2. 组装入口
`engine.New(Deps)` 的 M1 接口、组装顺序和测试由实施叶子 **`E.01.01 内核组装`** 定义（`P.09` K408）。本节只定边界：

```go
// engine/engine.go（实施归 E.01.01）
type Deps struct { /* M1：Store、Blobs、Clock、Secrets、Assets、Models、Tools、Pools、Instance、Logger */ }
func New(d Deps) (*Engine, error)
func (e *Engine) Store() store.Store
func (e *Engine) Blobs() blob.Store
func (e *Engine) Hub() *obs.Hub
func (e *Engine) Events() *obs.Writer
func (e *Engine) Registry() *schema.Registry
func (e *Engine) Ops() *op.Pipeline
func (e *Engine) Runs() *run.Manager
func (e *Engine) Authz() authz.Checker
func (e *Engine) Executors() (*exec.Registry, error)
func (e *Engine) Close(ctx context.Context) error

// E.01.02 独立增量：按图/分支分发提交后的图事件；不改变 obs.Hub/EventStore。
func (e *Engine) GraphEvents() *GraphHub
func (e *Engine) OpenGraph(ctx context.Context, graphID, branch string, from int64) (
    sub *GraphSub, head int64, records []gen.OpRecord, tooFar bool, err error)

type SecretResolver interface {
    Resolve(ctx context.Context, name string) (string, error)   // 只在发请求的那一刻调用（S.03-R3）
}
```
- 价格表、用量统计、链路追踪、模型编排、崩溃恢复（原来的 `Pricing`、`Meter`、`Tracer`、`Orchestrator()`、`Recover()`）不在 M1 的接口里；等对应里程碑的叶子按 `E.01-R5` 增加，不放空实现。
- 内置资产由调用方以 `fs.FS` 传入（`Assets`，根是仓库的 `schema/` 目录），`engine` 不 import 仓库的 `schema/` 目录（`E.03-R4`）。

## 3. 执行器和值（M1）
以下是跨包签名的唯一定义；`E.14.15` 按此实现。它们是运行内存类型，不新增 `gen` 或线协议。`Kind()` 是注册键：内置原子节点用 NodeDef 的 `name`（如 `Agent`、`资源`；实际 YAML 不填 `entry`），编程式扩展用声明的 `impl.entry`。

```go
type Executor interface {
    Kind() string
    Caps() Caps
    Validate(n *graph.Node, g *graph.Graph, reg schema.View) []gen.Diag // 启动冻结预检，不收窄编辑态
    Run(rc RunCtx, in Inputs) (Outputs, error)
}
type Caps struct { Model, Tools bool }
type Params map[string]any // 已按 默认值 → 实例值 → 提升端口值 求值的 JSON 快照

type Value struct {
    Type string
    Data any                 // 解码的 JSON；内联 null 是一个值，不等于端口缺席
    Ref blob.Ref             // 工作区内容地址；若同时有 Data，只能是该内容的内联表示
    Taint, Partial bool
    TaintSrc []string
    Inherit map[string]any   // 与业务 Data 分开，E.13.06
}
type Input struct {
    Port string              // 目标逻辑端口；Slot 为实际动态插口（如 in[2]），普通端口为空
    Slot string
    EdgeID gen.Ulid
    From gen.PortRef         // 上游节点和出口，不是污染来源
    Value Value
}
type Inputs []Input          // 每条激活连线一项；单条值本身可以是 JSON 列表
type Outputs map[string]Value // 只有实际激活的出口有键；nil 值载荷仍可激活出口

type Cacheable interface { CacheKey(rc RunCtx, in Inputs) (string, bool) }
type EarlyReady interface {
    DeadlineAfter(p Params) time.Duration // 0 不设截止；正值由运行计时并唤醒
    Early(p Params, expired bool) func(arrived, total int) bool
}
```
输入从冻结图组装：按逻辑端口名、端口内按 `C.04.04` 排（multi 按源 `pos.y`、`pos.x`，平局按边 ID；dynamic 按插口数字）；只取已到且激活的边，不补 null，不把一条列表值摊平成多条。普通端口至多一项。`Run` 和 `CacheKey` 收到同一份有序输入、有效参数及只读快照。`CacheKey` 必须覆盖所有影响输出或其元数据的条件，不确定就返回 `("", false)`；`Early` 返回 nil 走普通判定，其余与 `sched.ReadyInput.Early` 同型，不引入 `sched` 依赖。

## 4. RunCtx（M1 最小运行边界）
```go
type RunCtx interface {
    context.Context
    RunID() string
    Loc() gen.Loc
    Node() *graph.Node
    Params() Params
    Meta() map[string]any                  // 分支表达式的只读运行元数据
    View() schema.View                     // schema.Registry.Snapshot()，不是 Live()
    HasOutput(port string) bool            // 冻结图中本出口有线，不等同于本次激活
    HasProvider(name string) bool          // 只查冻结配置，不探活、不解密钥
    Blobs() blob.Store                     // 运行限定的读写视图，非全局存储入口
    Log(level slog.Level, msg string, kv ...any)
    LLM(provider, model string) (llm.Client, error)
    ToolRateLimit(id string) int           // 运行许可的每分钟上限；0 表示此层不限，不代表获准调用
    Tool(id string, opt ToolOpts) (tools.Handle, error)
}
type ToolOpts struct {
    Scope string                 // 直接调用为空；Agent 用 turn/index，区分同参的两次调用
    MinRisk tools.Risk           // 与声明取较高者
    Rate int                     // 每分钟上限；0 沿用运行配置，只许收紧
    Trim tools.TrimOpts
}
```
- `Caps` 是执行器声明，不是授权书。仅注册键 `Agent` 可声明 Model，只有该已注册执行器且运行允许时才发 `llm.Client`。工具同样须有 `Caps.Tools` 且工具在本运行许可范围。先检查再取句柄，拒绝返回 `ErrCapDenied`，后端调用为零。`Tool` 不暴露 `Impl`；`Handle.Call(rc, args, taint)` 仍做逐调用授权。⑥a 只交这些边界、能力门及测试替身，真实运行服务由 ⑥c/⑦ 注入。
- `HasOutput` 读 `ScopeOf(nodeID).Out(nodeID, port)`；资源可据此检查 `items`，工具可区分 `endpoint`、`result` 或兼有。`View` 查钉住版本的角色卡，`Blobs` 读工作区列表、写长提示词；分支从 `Loc` 和 `Meta` 读环境，不访问时钟或全局图。
- ⑥b 只在真实调用点增加**窄的类型接口**：例如只读模型规格返回 `llm.Caps`（不给装配节点 client），用 `ctxasm.Counter`、`ctxasm.Summarizer` 接装配，底座文本由组装传给提示词环境；内部摘要委托 Agent，不能把 `Caps.Model` 发给装配节点。模型/装配事件、流式输出的类型和接线在对应叶子复查；不要用 `any` 服务袋、空实现或 `panic("TODO")` 提前占位。
- 回放、人工、升级、子图、检查点/恢复和预算系统不在本片接口中；需用时按 E.01-R5 增加。M1 不把 `Replaying()`、`Ask()`、`Subgraph()` 等远期设计当成已有能力。

## 5. 其他核心接口的位置
| 接口 | 定义在 | 文档 |
|---|---|---|
| `store.Store` 及各仓库 | `engine/store/store.go` | `E.07.01` |
| `blob.Store` | `engine/blob/blob.go` | `E.08` |
| `llm.Client`、`llm.Registry` | `engine/llm/llm.go`、`engine/llm/registry.go` | `E.10.01` |
| `tools.Impl`、`tools.Handle`、`tools.Registry` | `engine/tools/tool.go`、`engine/tools/handle.go`、`engine/tools/registry.go` | `E.11.01` |
| `authz.Checker` | `engine/authz/check.go` | `E.06.02` |
| `sched.Clock` | `engine/sched/clock.go` | `E.15.04` |

## 6. 规则
- **E.01-R1** 执行器**不得**直接访问 store、HTTP、文件系统、环境变量、全局变量；一切外部能力从 `RunCtx` 拿（便于测试和回放）。
- **E.01-R2** 执行器返回的错误必须用 `exec.Fail(class, err)` 包装，`class` 取 `C.11` §4（`G.05.01-R9`）。
- **E.01-R3** 执行器不修改节点状态（`C.07-R4`）；状态只由调度器根据执行器的返回和 `RunCtx` 调用推进。
- **E.01-R4** 回放不得发出真实模型或工具请求（INV-13）；录放适配与回放入口另由 `E.16.05` 落实，M1 不提供伪回放。
- **E.01-R5** 接口变更是契约变更：按 `C.01` §5.2 的破坏性修改流程走，并同步本文。

### 实施归属（本规范不重复领文件）
- `engine/engine.go`、`engine/doc.go`、`engine/opstore.go` 与 `E01-T1`–`T5` 归实施叶子 `E.01.01 内核组装`（第 ⑦ 片，`P.09` K408）。
- `E.01.02` 独立授权 GraphHub 与生产图事件接线的兼容增量：新增可选 op.Options.GraphBus，普通提交/合并的post同时携带图ID与分支；旧Bus fallback保持；不改冻结E.01.01正文或obs.Hub/EventStore。
- §3–4 的 `engine/exec` 根文件、能力门及 `exec/exectest` 归 `E.14.15`。`E01-T3`（无模型声明不能取 client）在该叶子实跑，与注册期 `E0301-T11` 分别验证；不是在 `schema` 放一个同名测试。
- `tools/depcheck/rules.yaml` 与原 `E01-T1`（现 `G0301-T3`）仍归 `G.03.01`（K254）。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 登记E.01.02图事件总线独立兼容增量和GraphEvents出口，保留旧Bus及obs/store合同 | P.09 K461；图事件信封缺分支上下文，生产Op未接事件源 |
| 2026-11-24 | §1 表补全 `exec`（`obs`、`blob`）、`sched`（`exec` 的接口）、`orch`（`gen`、`graph`）、`mcp`（`gen`），与 §3、§4 的接口一致；机器可读版 `rules.yaml` 和 `E01-T1` 移到 `G.03.01` | `P.09` K254 |
| 2026-11-27 | §3–4 收敛为 M1 签名，明确能力门、扩展边界及测试归属 | K276 已登记；K277 本轮由主线登记 |
| 2026-12-05 | §2 改成 M1 的组装入口：接口、组装顺序和测试由新建的实施叶子 `E.01.01 内核组装` 定义；去掉 M1 没有的价格表、用量、追踪、编排、恢复；内置资产改由调用方以 `fs.FS` 传入。下级加 `E.01.01` | `P.09` K408 |
