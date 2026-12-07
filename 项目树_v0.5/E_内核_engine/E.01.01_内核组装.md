# E.01.01 内核组装

| 项 | 内容 |
|---|---|
| 编号 | E.01.01 |
| 类型 | 实施 |
| 上级 | E 内核 engine/ |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `E.01` §2、§5；`E.07.01`、`E.08`、`E.09.01`、`E.10.01`、`E.11.01`、`E.14.15`、`E.15.02`、`E.16.01`、`E.16.07`、`E.16.08`；`P.09` K408、K434 |
| 最后修改 | 2026-12-07 |

## 1. 职责
`engine.New(Deps)`：把内核的各个部件按依赖顺序组装起来，交给产品层一个可以用的内核。M1 只组装已经交付的部件：存储、工作区、时钟、事件中心、模型注册表、工具注册表、内置资产（节点定义、类型、配方、角色卡、文案、厂商差异表、系统底座）、Op 流水线、运行管理器。

## 2. 不做什么
- 不读配置文件、不决定数据目录、不打开密钥库（这些是 `cmd/anydoor` 和 `internal/app` 的事，`B.02`、`B.06`）；本叶子只接收已经准备好的依赖。
- 不实现 `Deps` 里 M1 没有的部件：价格表、用量统计、链路追踪、模型编排、崩溃恢复。`E.01` §2 里的 `Pricing`、`Meter`、`Tracer`、`Orchestrator()`、`Recover()` 不出现在 M1 的接口里，等对应里程碑的叶子按 `E.01-R5` 加（不在本叶子里放空实现）。
- 不加载扩展包、不连 MCP（`E.04`、`E.12` 都在 M2 之后）。

## 3. 继承的上级约束
`E.01` §1（依赖方向：`engine` 根包可以 import `engine/**`，不能 import `internal/**`、`cmd/**`）、`E.01-R5`、`E-R3`（不用全局可变状态，依赖都从 `Deps` 注入）、`E.03-R4`（内置资产由调用方以 `fs.FS` 传进来，`engine` 不能 import 仓库的 `schema/` 目录）、`E.10-R7`（协议在组装处显式传给 `llm.NewRegistry`）、`E.10.01` §5.3、`S.03-R3`（密钥只在发请求时解析）、`E.11-R4`（工具的资源池、账本、计数在组装处接上）、`E.14.15` §6（执行器只在组装阶段注册，发布后只读）。

## 4. 接口
```go
// engine/engine.go
// Deps 是内核的全部依赖（M1）。指针、接口为 nil 表示没有这一项；必填项缺失时 New 返回错误（E01-T2）。
type Deps struct {
    Store    store.Store      // 必填
    Blobs    blob.Store       // 必填
    Clock    sched.Clock      // 必填：生产用 sched.RealClock，测试用 sched.NewVirtualClock
    Secrets  SecretResolver   // 必填：按密钥名取密钥（S.03-R3）；平台层的 secret.Store 满足它
    Assets   fs.FS            // 必填：仓库 schema/ 目录的只读视图（根就是 schema/）
    Models   ModelConfig      // 模型提供方配置（models.providers）；可以为空
    Tools    ToolConfig       // 工具（M1 只有内置的 ws_read）和资源池配置；可以为空
    Pools    sched.Config     // 资源池配置（pools.global_concurrency）
    Instance string           // 必填：进程实例 ID（运行租约的 owner）
    Logger   *slog.Logger     // nil 时丢弃
}

type ModelConfig struct {
    Providers []llm.ProviderConfig
    Demo      bool // 演示模式（--fake-llm）：由 E.10.08 的演示模式接线处理
}
type ToolConfig struct {
    Tools []tools.Impl // 在组装处显式给出（内置工具由调用方逐个构造），不用 init
}

type Engine struct{ /* 私有 */ }

func New(d Deps) (*Engine, error)
func (e *Engine) Store() store.Store
func (e *Engine) Blobs() blob.Store
func (e *Engine) Hub() *obs.Hub                 // 运行流、会话流的实时事件（SSE 订阅中心用，B.05.01）
func (e *Engine) Events() *obs.Writer           // 产品层写会话事件（B.06.01）
func (e *Engine) Registry() *schema.Registry    // 已加载内置资产的注册表
func (e *Engine) Ops() *op.Pipeline
func (e *Engine) Runs() *run.Manager
func (e *Engine) Models() llm.Source
func (e *Engine) DefaultModel() (llm.Target, bool)
func (e *Engine) Authz() authz.Checker
func (e *Engine) Executors() (*exec.Registry, error) // M1 的六项执行器表（builtin.NewM1 + 资源等四项）
func (e *Engine) Close(ctx context.Context) error

type SecretResolver interface {
    Resolve(ctx context.Context, name string) (string, error) // 只在发请求的那一刻调用（S.03-R3）
}
```

## 5. 行为
1. **组装顺序**（依赖在前）：注册表 `schema.NewRegistry` 并 `LoadBuiltin(Assets)` → 事件中心 `obs.NewHub(1024)` 和写入器 `obs.NewWriter(Store.Events(), hub, …)` → 模型注册表 `llm.NewRegistry(协议三种, quirks.Load(quirks.Files), Secrets, …)` 并 `SetProviders(ModelConfig.Providers)` → 工具注册表 `tools.NewRegistry()` 并逐个 `Register` → 资源池 `sched.NewPools(Pools, Clock)` → Op 流水线 `op.New(op.Options{Repo: NewOpStore(Store), View: Registry.Live(), Authz: authz.Fixed{}, Now: Clock.Now, NewID: …, Logger})` → 运行管理器 `run.NewManager(run.ManagerConfig{Store, Blobs, Registry: Executors 的 schema 视图, Executors, Authz: authz.Fixed{}, Graphs: Ops, Clock, NewID, Owner: Instance, Lease, Hub, Pools, Logger})`，并接上 `E.16.07` 的模型、工具服务。厂商差异表是 `engine/llm/quirks` 随包嵌入的运行时数据，不属于 `Assets` 的 `schema/` 资产。
2. **内置资产**：`Assets` 是只读的 `fs.FS`，根目录就是仓库的 `schema/`。测试里用 `os.DirFS("../../schema")`；产品程序里由 `internal/app` 提供一份嵌入的（`go:embed`，见 `B.06` 的归属说明）。注册表加载失败（资产文件格式错）是组装失败：`New` 返回带文件名和行号的错误。
3. **演示模式**：`ModelConfig.Demo` 为真时由 `E.10.08` 的 `fake.NewDemoSource` 包装已注册的模型源；运行管理器收到这个 `llm.Source`，`Engine.Models()` 返回它，`Engine.DefaultModel()` 返回 `fake/large-model`。为假时 `Engine.Models()` 返回普通 `llm.Registry`，`DefaultModel()` 返回 `false`。
4. **执行器表**：`Executors()` 用 `exec/builtin.NewM1` 收录 `Runs().Executors()` 交出的 Agent、上下文装配执行器（`E.16.07`），加上资源、工具、分支、汇合四项。注册只在组装阶段做一次，之后只读。
5. **关闭**：`Close` 按 `B.01` §4 的顺序：先停止接收新的运行启动，再调用 `Runs().Shutdown`（等待在途 `Start` 完成并等待所有活动句柄到安全点，最多 10 秒）→ 刷新事件写入 → 关闭存储。`Store`、`Blobs` 由调用方打开，也由调用方关闭；`Close` 只关内核自己建的东西。

## 6. 不变量
- 内核里没有全局可变状态：所有部件都挂在 `Engine` 上，两次 `New` 互不影响
- `engine` 根包不 import `internal/**`、`cmd/**`、`net/http`
- 内置 `schema/` 资产只从 `Assets` 读；厂商差异表是 `engine/llm/quirks` 自带的嵌入运行时数据，`engine` 不 import 仓库的 `schema/` 目录

## 7. 错误处理
必填依赖缺失、资产加载失败、提供方配置不合法、执行器注册冲突：`New` 返回错误，不留下半组装的 `Engine`。

## 8. 验收标准
1. 用 `memstore`、内存 blob、虚拟时钟、假密钥解析器、`os.DirFS` 资产组装出的内核，能提交 Op、启动一次运行并跑到终态
2. 缺任一必填依赖时 `New` 返回错误，错误里写明缺的是哪一项
3. 演示模式的 fake Provider、默认模型和不联网调用由 `E.10.08` 的演示模式修复验收
4. 内核可以在 `memstore` + `llm/fake` + 虚拟时钟下完整测试，不需要网络和磁盘（`E-R5`）

### 实施卡
- 要建 / 要改的文件：`engine/engine.go`、`engine/engine_test.go`、`engine/doc.go`、`engine/opstore.go`
- 说明：`engine/opstore.go` 只许为了满足 `op.Options` 的新增要求做必要的适配；已有的函数签名不改。
- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）；`engine/op/`、`engine/run/`、`engine/exec/`、`engine/llm/`、`engine/tools/`、`engine/store/`、`engine/obs/`、`engine/sched/`、`engine/schema/`、`tools/depcheck/rules.yaml`
- 测试用例（都在 `engine_test.go` 里，用 `t.Run("E01-Tn 名称", …)` 起名）：
  - `E01-T1 组装可用`：用 `memstore`、内存 blob、虚拟时钟、假密钥解析器、`os.DirFS("../../schema")` 组装；`Registry().Snapshot()` 里有 13 个内置节点定义；`Executors()` 恰好六项；经 `Ops()` 建一张图、`Runs().Start` 启动一次运行，跑到 `done`，事件流里有 `run.created`、`run.status`
  - `E01-T2 缺必需依赖`：依次把 `Store`、`Blobs`、`Clock`、`Secrets`、`Assets`、`Instance` 置空，`New` 都返回错误且错误里写明缺的是哪一项
  - `E01-T4 两次组装互不影响`：两次 `New` 得到两个 `Engine`，各自的注册表、事件中心、运行管理器是不同的实例；一个 `Close` 不影响另一个
  - `E01-T5 内置资产从 Assets 读`：换一份只有 `nodedefs/` 的 `fstest.MapFS`，`New` 返回带文件名的错误，不留半组装的 `Engine`
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - `E01-T6 关闭等在飞运行退出`：由 E.16.08 运行管理器关闭修复叶用阻塞执行器保持运行活动；调用 `Close` 后断言在途执行完成、句柄 `Done` 已关闭且持久化运行保持 `running`，供下次启动恢复；不访问网络。
  - `E01-T3 演示模式`：在 `E.10.08` 的演示模式修复中验收 `ModelConfig{Demo: true}` 的 fake Provider、默认模型和不联网调用；本叶不重复验收
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-05 | 新建：内核组装的 M1 口径。`E.01` §2 原来把 `engine.New` 归给"⑦ 总组装"，但没有叶子能领；`Deps` 里的价格表、用量、追踪、编排、恢复在 M1 都没有实现，内置资产也没有入口 | `P.09` K408 |
| 2026-12-06 | R21 复查：厂商差异表改从 `quirks.Files` 读取；演示模式由 E.10.08 的 `DemoSource` 提供，新增 `Models()`、`DefaultModel()`，E01-T3 移入 E.10.08 的跨叶验收；本叶不在 `engine/llm` 里手写 fake 协议 | `P.09` K419；沟通.md Q39、Q40 |
| 2026-12-07 | K434/Q65–Q66：Close 先停止新启动，再调用 `Runs().Shutdown`；确定性在飞运行及 Start/Shutdown 并发测试归 E.16.08，E01-T4 保持“两次组装互不影响” | `P.09` K434；沟通.md Q65、Q66 |
| 2026-12-08 | 状态改为“冻结”：M1-⑦ squash 合并进代码仓库 `main`，提交 `23d1ac6` | m1-api 片级门禁与交叉评审通过；`G.02.06-R21` |
