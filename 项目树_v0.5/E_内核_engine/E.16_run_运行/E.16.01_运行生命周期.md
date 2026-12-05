# E.16.01 运行生命周期

| 项 | 内容 |
|---|---|
| 编号 | E.16.01 |
| 类型 | 实施 |
| 上级 | E.16 run 运行 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | 引03 |
| 最后修改 | 2026-12-05 |

## 1. 职责
实现运行的创建、快照冻结、调度循环、完成判定，以及 `RunCtx` 的具体实现。

## 2. 不做什么
- 不实现节点的执行逻辑（`E.14`）

## 3. 继承的上级约束
`C.07`、INV-11、INV-12、`E.15-R1`。

## 4. 接口
```go
type Manager struct{ /* 活动运行表 */ }
func (m *Manager) Start(ctx context.Context, req StartRequest) (*RunMeta, error)
type StartRequest struct {
    GraphID, Branch string; Version int64      // 0 = 最新
    Inputs  map[string]json.RawMessage        // 根图入口
    Budget  *obs.Budget
    By      gen.Actor
    ReplayOf, ForkOf string; ForkSeq int64; ForkLoc *gen.Loc   // E.16.05
}
func (m *Manager) Get(id string) (*Run, bool)
func (m *Manager) Pause(ctx context.Context, id string, by gen.Actor) error
func (m *Manager) Resume(ctx context.Context, id string, by gen.Actor) error
func (m *Manager) Cancel(ctx context.Context, id string, by gen.Actor, reason string) error

type Snapshot struct {
    GraphID string; GraphVersion int64
    Graph        *graph.Frozen          // 已展开：ref 子图按 pin 内联；声明式节点已展开（E.04）
    RegistryHash string
    Mandates     []gen.Mandate          // 运行开始时生效的授权书
    Inputs       map[string]json.RawMessage
    Budget       obs.Budget
    Seed         int64
}
```

## 5. 行为
1. **Start**：授权 `run.start`（`E.06.02`）→ 读图 → 全量校验（零 error，`E.03-R2`）→ 按里程碑展开引用和声明式节点 → 冻结预检 → 快照存工作区 → 创建 `hx_runs`（pending）→ 写 `run.created` → 取租约 → 启动调度 goroutine。
   - M1 冻结预检按本次执行器注册表逐节点检查，不按类型名列白名单。即使汇合执行器已注册，`shape=dict` 在 M1 仍须明确拒绝，指出节点和不支持的参数；不得静默转为 `list`。任一预检拒绝均不创建 run、不写 `run.created`。这些限制不用于加载或编辑图。
2. **冻结**完成 → `run.status: pending → running`。
3. **调度循环**（单写者）：`seed` → 循环 { 派发就绪节点（全局并发 + 资源池粗过滤）→ 等事件（执行器完成、审批结果、取消、定时器、安全点补丁）→ 先写事件再更新状态 → 重新判定受影响的下游 }。
4. **完成判定**：根图所有出口端口节点都到终态 → `done`；有未处理的失败沿升级冒到根图 → `failed`（剩余节点转 cancelled）；取消传播完成 → `cancelled`。
5. **暂停**：停止派发；执行器在下一次调用 `rc.LLM / Tool / Emit / Checkpoint` 时阻塞（安全点）；继续时释放。暂停超过 24 小时自动取消。
6. 结束：写 `run.status` 终态（带用量汇总：`cost: {tokens, cost_micros}`，`tokens` 是本次运行全部模型调用的输入加输出 token，不含缓存命中；形状与节点 `done` 的 `cost` 相同，`C.06.02` §3；只在终态写，`P.09` K402）、释放租约、保存最终视图。运行期间每写一条 `llm.call`，就在同一事务里把这次调用的 `usage: {in, out, cached}` 和 `cost_micros` 经 `Runs().AddUsage` 累计到 `hx_runs`（`E.07.01`），`RunMeta.usage`、`RunMeta.cost_micros` 由此而来；取消、失败的运行保留已发生的用量。

- **复查时并入（`P.09` K265）**：状态投影（节点状态、时间线）、`Replay`、视图快照（`hx_run_views`，每 2 秒或 200 条事件一份，存工作区）从 `E.09.01` 移来，`E0901-T3`（`C07-T2` 重放一致）在本叶子跑；背压（流式输出、扇出向下游传值走有界 channel，容量 = 下游并发 × 2）从 `E.15.02` 移来；用 `E.09.01` 的 `Writer`、`E.15` 的 `Judge`、`Queue`、`PoolSet`。M1 的验收改用假执行器跑直线图（闭环迭代模板要循环、扇出，M2）；没有执行器的节点在冻结时拒绝，错误码和文案复查时定（K256）。

- **K279 契约接收**：按 `C.06.02` §3、§5.1 收束未处理失败并映射工具调用状态；缺少失败结果引用时先写脱敏错误内容，不能虚构 `result_ref`。对应 `E1601-T9` 验收。
  - **缓存（K284，Q6 答复）**：M1 运行层不调用缓存查找，也不接 `exec` 的 CacheKey，节点一律实际执行。`E1403-T2` 在 ⑥c 只断言不命中、`done` 不变 `cached`。缓存键是否含 RunID/Loc、`idle→cached` 是否可达，随 M2 复查一起定。
  - **queued 时机（K286）**：`sched.Judge` 返回 `Ready` 时调度器写 `node.state: queued`（输入就绪）；通过全局并发粗过滤、真正派发执行时才写 `running`（拿到资源，`E.15.02` §5）。粗过滤不通过的节点停在 `queued`，不回 `idle`，下一轮调度再试。M1 不出现 `running → queued` 的重试回排（重执行入口在 M2）。

## 6. 不变量
- 运行状态只按 `C.07` §2 转换
- 同一运行同时只有一个调度循环（租约保证）

## 7. 错误处理
快照冻结失败（校验 error）：返回 422 `invalid_graph`，不创建运行；冻结预检拒绝（缺执行器、参数在 M1 不受支持）：返回 422 `run_unsupported`，`details` 为 `{node, reason: executor_missing|param_unsupported, param?}`，不创建 run、不写 `run.created`（`P.09` K256、K280）；执行器 panic：该节点 failed（internal），不影响其他节点（`G.05.01-R7`）。

## 8. 验收标准
1. M1 用假执行器跑直线图至 `done`（K265），全程使用启动快照；闭环迭代模板与 `E.16.02` 热更新留到 M2 随循环验收（K276）。
2. 暂停与继续
3. 校验不通过时不创建运行
4. 执行器 panic 隔离
5. 终态时所有节点都在终态（C.07-R7）

### ⑥c 跨叶验收接收清单（待验；K276 / K277）

前三项接自 ⑥a；重放项接自 `E.09.01`（K265）。均保留来源编号，以下是运行层应验证的结果，不是 ⑥a 已通过的结论。

| 原用例（来源） | ⑥c 接收叶 | 运行层断言 |
|---|---|---|
| `E1401-T2`（`E.14.01` 资源） | `E.16.01` 冻结 | `pin=link` 在启动时解析为当时最新的具体版本并记入快照；随后发布新版，本次运行仍使用快照中的版本。 |
| `E1406-T2`（`E.14.06` 汇合） | `E.16.01` 唤醒，`E.16.06` 取消 | 提前就绪只软取消独占且未完成的上游，共享上游和已完成上游不变。乱序完成时，输出仍按动态插口的数值顺序排列（如 `in[2]` 在 `in[10]` 前），不按完成顺序。另设 `wait=timeout`、无上游完成事件：推进调度时钟到期须唤醒等待中的汇合；无输入时记 `timeout` 失败。 |
| `E1408-T2`（`E.14.08` 分支） | `E.16.01` 调度 | 未激活出口的专属下游不被派发，节点状态进入 `skipped`；激活出口的下游照常执行。仅检查分支输出不足以通过。 |
| `E0901-T3`（`E.09.01`，对应 `C07-T2`） | `E.16.01` 投影 | 从空状态按序重放本次运行的事件，逐节点比对重放所得终态与运行结束时的内存投影，并比对运行终态。 |

来自 ⑥b 的运行层验收（K278 候选；待验，不改变上面 ⑥a 四项）：

| 来源 | ⑥c 要用真实运行路径证明的结果 |
|---|---|
| `E1403-T1` | 原子发布完整可信包、Seen 和 `ctx.assembled`；按激活边的生产者执行/出口读取。不同迭代、相同公开值但不同段元数据不可串读；失败不发布、不激活。 |
| `E1403-T2` | **M2（K284）**：正向命中后恢复完整输出、引用权限和可信包再投影为 `cached`，随重执行入口验收。⑥c 只验反向：不同 RunID / Loc / 节点不命中，`done` 不变 `cached`；不能恢复就实际执行，不得只改状态。 |
| `E1403-T4` | 内部摘要有独立子执行位置，取消传递、usage 和终态可追溯，每次实际调用仅一条持久化 `llm.call`；⑥b 钩子测试不能代替。 |

`E1601-T3` 另设两个独立的 M1 预检场景，不占用上述来源编号：

- **参数支持**：注册汇合执行器，加载、编辑并保存 `shape=dict` 后仍为 `dict`。冻结须报该参数在 M1 不受支持，既无 `hx_runs` 记录也无 `run.created`；同图改为 `list` 可通过此项预检。
- **执行器注册**：13 种内置节点均可加载、搭图和编辑。用同一张参数有效的图，仅切换所需执行器的注册状态：缺注册时冻结拒绝且不创建 run，全部注册时通过此项预检；不要求注册全部 13 种才能编辑或启动该图。

### 实施卡
- 要建 / 要改的文件：`engine/run/manager.go`、`engine/run/run.go`、`engine/run/start.go`、`engine/run/loop.go`、`engine/run/snapshot.go`、`engine/run/projection.go`、`engine/run/views.go`、`engine/run/runctx.go`、`engine/run/control.go`、`engine/run/adapter.go`、`engine/run/run_test.go`、`engine/run/start_test.go`、`engine/run/projection_test.go`、`engine/run/views_test.go`、`engine/run/snapshot_test.go`（K280；Q3 答复）
  - `start.go`：启动事务，顺序照 §5 第 1 条。`projection.go`：K265 状态投影与 `Replay`，`E0901-T3` 在 `projection_test.go` 跑。`views.go`：视图快照，每 2 秒或 200 条事件一份。`snapshot.go` 含 `shape=dict` 参数预检（`param_unsupported`，`param: "shape"`）。
  - `adapter.go` 用单数（候选的 `adapters.go` 改名），负责 K279 工具记录映射与 K285 的 `llm.call` `text`、`llm.fallback` `kind` 写入。
  - `control.go` 的包内接缝，全部不导出，共 5 项（Q4 答复）：① 带原因的根取消；② 暂停/继续闸门；③ 安全点等待（`rc.LLM / Tool / Emit / Checkpoint` 经它阻塞）；④ 按执行的子 context 取消（带 cause，供 `E.16.06` 软取消 `first_satisfied` / `k_of_n_satisfied` 使用）；⑤ 迟到结果丢弃（取消后到达的结果不激活下游，K274 收尾不变）。候选的 `CancelControl` 移到这里并改为不导出。`E.16.06` 的 `cancel.go` 做硬取消、软取消的编排；它对本叶文件的改动范围见 `E.16.06` 实施卡（`P.09` K297、K299、K400、K401）。
  - 卡内用例编号不变，可以按文件分散到上述测试文件，relay check ⑤ 按编号统计覆盖。候选代码只作参考，不整体搬过来。
- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例：
  - `E1601-T1 模板全流程`：M1 假执行器直线图；完整闭环模板留到 M2
  - `E1601-T2 暂停继续`
  - `E1601-T3 校验拦截`
  - `E1601-T4 panic 隔离`
  - `E1601-T5 终态一致`
  - `E1601-T10 用量汇总`：两次假模型调用后，终态 `run.status` 的 `cost` 等于两次调用之和（`tokens` 为输入加输出），存储里的 `RunMeta.usage`（`in`、`out`、`cached`）和 `cost_micros` 也等于两次之和；取消的运行保留已累计的用量；没有模型调用的运行，终态 `cost` 是 `{tokens: 0, cost_micros: 0}`（`P.09` K402）
  - `E1601-T9 适配器记录`：接 `C.06.02` §5.1（K279），用真实 Handle 与受控替身核对 succeeded/failed/deduplicated 到四种事件状态的映射；失败和拒绝的 result_ref 可从本运行授权的工作区读出脱敏错误，另一运行即使知道相同引用也不能获得读取权；未知状态或写入失败不得发布结果；取消后 Finish/OnCall 恰一次，迟到结果不激活。
  - `E1403-T1 运行发布交接`：上述 ⑥b 接收项。
  - `E1403-T2 缓存反向`：⑥c 只验不命中与不伪造 `cached`；正向命中移到 M2（K284）。
  - `E1403-T4 内部摘要运行记录`：上述 ⑥b 接收项。
  - `E1401-T2 快照钉住版本`：上述 ⑥a 接收项（`pin=link` 在启动时解析为当时最新的具体版本并记入快照）。
  - `E1406-T2 汇合的唤醒、顺序与超时`：上述 ⑥a 接收项里归本叶子的那一半（K294）：汇合提前就绪时唤醒；乱序完成时输出按动态插口的数值顺序排列；`wait=timeout` 时推进调度时钟到期唤醒、无输入时记 `timeout` 失败。软取消那一半在 `E.16.06` 跑。
  - `E1408-T2 分支下游跳过`：上述 ⑥a 接收项：未激活出口的专属下游不被派发、节点状态进入 `skipped`；激活出口的下游照常执行。
  - `E0901-T3 重放一致`：上述接收项（`C07-T2`），在 `projection_test.go` 跑。
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-04 | 接收 `C.06.02` §5.1 的运行记录验收 E1601-T9；状态仍为草稿，不据此领取 | `P.09` K279；⑥c 前置契约修复 |
| 2026-12-04 | K280 定控制接缝与白名单、冻结预检错误码 `run_unsupported`；K284 将 E1403-T2 正向命中移到 M2；状态仍为草稿，待 C.11、C.06.02 契约修复冻结后改已审 | `P.09` K280、K284 |
| 2026-12-04 | 补登白名单（start/projection/views 及 4 个测试文件，`adapter.go` 单数）、control.go 5 项包内接缝、M1 不查缓存结论；queued 时机与 E.15 统一裁决待答复，状态仍为草稿 | 沟通.md Q3、Q4、Q6 答复 |
| 2026-12-05 | 实施卡的"测试用例"补上接收表里已有、但这里漏登记的四个编号：`E1401-T2`、`E1406-T2`（归本叶子的一半）、`E1408-T2`、`E0901-T3`；去掉 `E1601-T9` 里过时的"待本叶设计完整定稿后实施"。用例内容不变，代码已在第 ⑥c 片实现 | `P.09` K294；实施时发现（沟通.md Q14） |
| 2026-12-05 | K286 定 queued 时机（Judge 返回 Ready 时写 queued，派发时写 running，粗过滤不通过停在 queued）；C.11、C.06.02 的 R21 修复已合并冻结（`635da88`、`51b0db9`），K280 ④ 的领取前提满足；状态改为"已审" | `P.09` K286；用户授权设计方代表自主推进 |
| 2026-12-05 | §5 第 6 条写明用量汇总的做法：每条 `llm.call` 在同一事务里经 `Runs().AddUsage` 累计进 `hx_runs`，终态 `run.status` 带 `cost: {tokens, cost_micros}`；实施卡新增 `E1601-T10 用量汇总`。交叉评审发现实现漏做这一条（评审记录第 6 行），状态仍是已审，合并前补做 | `P.09` K402；`docs/relay/m1-exec-run.review.md` |
| 2026-12-05 | 状态改为"冻结"：M1 第 ⑥c 片 `m1-exec-run` squash 合并进代码仓库 `main`，提交 `35897d6fdcd856ced387511bd354d27f559e98e6`（`G.02.06-R21`）；实施卡里关于 `E.16.06` 的那句改为指向它的实施卡（K297、K299、K400、K401 把 `loop.go`、`run.go`、`manager.go`、`run_test.go` 的部分改动算进 `E.16.06` 的修复范围） | 独立交叉评审通过（`docs/relay/m1-exec-run.review.md`）；设计方代表合并推送 |
