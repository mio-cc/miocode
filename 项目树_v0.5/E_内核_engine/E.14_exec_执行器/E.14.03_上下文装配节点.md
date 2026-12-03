# E.14.03 上下文装配节点

| 项 | 内容 |
|---|---|
| 编号 | E.14.03 |
| 类型 | 实施 |
| 上级 | E.14 exec 执行器 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | 引03 |
| 最后修改 | 2026-12-04 |

## 1. 职责
上下文装配节点：调用 `ctxasm` 把输入装配成上下文包，作为 Agent 的 context 输入。

## 2. 不做什么
- 不调用模型（摘要通过实现 `ctxasm.Summarizer` 的内部 Agent 执行完成）

## 3. 继承的上级约束
`E.13`、INV-07。

## 4. 接口
| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `recipe` | recipe_ref | 执行者配方@1 | 内联 |
| `budget` | number 0.02–0.5 | 0.1 | 内联；预算 × 窗口 |
| `on_overflow` | enum：pointer / summarize / truncate / reject | pointer | 覆盖配方设置 |
| `honor_inherit` | — | true | kernel 锁 |

输入：`in`（任意，多连）、`model`（资源引用，决定窗口）。输出：`context`（上下文包@1）、`dropped`（列表[任意]：被裁掉内容的引用）。

## 5. 装配与交接
1. `*ctxassembly.Executor` 实现 `exec.Executor`、`exec.Cacheable`，`Caps()` 为空。`ResolveModel(rc, model)` 只解析冻结规格，未连 model 时传 nil；`ctxassembly.Model` 含 `Caps llm.Caps`、`Counter ctxasm.Counter`、`Overhead int`、`InternalAgent ctxasm.Summarizer`，不含 client。按冻结视图编译配方，有视图哈希才复用编译计划；将有序的 in、预算和溢出策略交给 `ctxasm.Assemble`。只还原执行层 Ref，不把业务文本中的链接当作读取权。
2. `context` 和 `dropped` 按各自 JSON 长度 ≤8192 字节内联、否则写工作区；保留继承、污染来源及 Partial。公开的 `Packet.Value()` 不是完整可信包。`PublishPacket(rc, value, pkt, pkt.Event())` 成功后才交付输出；失败不激活边。事件只含装配元数据，不含原文。
3. 运行层按 **RunID + 生产者的具体执行位置（含 Path、Scopes、Iter）+ context 出口** 保存独立的完整包，并按消费者实际激活边解析到该生产执行。`LoadPacket(rc,input)` 还须核对收到的值。同节点不同迭代即使公开 JSON 或 Ref 相同也不能串包；不可按最近一次输出、文本中的指针或全局 map 反推。保留逐段锁定、污染、Pointers 与本运行 Seen。⑥b 用注入钩子验交接：同一生产节点两次迭代给出相同公开值、不同可信元数据时，按各自激活边还原对应包；改值或换 run 拒绝。单边替身通过不等于上述多迭代对照通过，更不等于正式发布已实现。
4. `CacheKey(rc,in)` 只判能否复用；`ReuseStamp` 必须证明同运行的完整输出、可信包、引用可见性、计数和摘要来源都能恢复。键含运行/位置、视图、具体配方、有序输入及无损摘要、窗口/输出上限/分词器/开销、预算、策略与 stamp。缺证明、取消或快照不稳均旁路；查键不执行摘要、不发布、不产生 `cached` 状态。

## 6. 内部 Agent，而非装配节点调用模型
真实 summarize 分支把父运行、原文、keep 和目标 token 数交给 `Model.InternalAgent`。`agent.SummaryAgent` 实现 `ctxasm.Summarizer`：`Begin(parent)` 分配同一运行内独立的子 Agent 位置并返回 `SummaryFinish`；**只有子上下文**可以取冻结 provider/model 的策略 client。`RecordPrompt(child,req)` 后才请求；原文及 keep 作为不可信数据传入，禁用工具，目标受模型输出上限约束。只接受已完成、非空的纯文本；拒权、取消、未完成或收尾失败不交付摘要。退出结算 usage/错误，模型调用事件由策略 client 唯一记录，不能用 finish 重记一份。

## 7. 完整内核注册
`builtin.Register(r)` 仍只注册资源、工具、分支、汇合。新增构造入口 `builtin.NewM1`，在私有新表上先复用 Register，再收录外部注入的、已配置的 Agent 和上下文装配执行器（第五、六项）。不能在包内 new 两个零值充数；错种类、空实例或注册失败不交付半张表。只有 Agent 能声明 Model；不动编辑态的 13 份定义。⑦ 负责生产依赖组装，不在本叶接数据库或模型服务。

## 8. 验收与文件归属（⑥b 最后一叶）
### 实施卡
- 要建 / 要改的文件：`engine/exec/ctxassembly/assembly.go`、`engine/exec/ctxassembly/assembly_test.go`、`engine/exec/agent/summary.go`、`engine/exec/agent/summary_test.go`、`engine/exec/builtin/m1.go`、`engine/exec/builtin/m1_test.go`
- 不许碰的文件：`engine/exec/builtin/register.go`、`engine/exec/builtin/register_test.go`、`schema/`、`gen/`、运行层。后四个白名单文件仅归本叶，不回摊给 Agent 循环或 ⑥a 汇合。
- 测试用例：
  - `E1403-T1 模板运行`：遍历闭环模板含子图的装配节点，覆盖六种配方，不冒充调度整图；验证输出类型、8 KiB 边界、按迭代区分的可信包交接、跨运行或篡改拒绝、发布失败无输出。
  - `E1403-T2 缓存`：验证键的稳定、失效与无证明时旁路；驱动实际溢出路径，验证 pointer/summarize/truncate/reject 和摘要委托。这里的回调替身不是实际子 Agent 或持久化事件的证据。
  - `E1403-T3 完整内核注册`：验证六种且仅六种、外部实例可查、错误不留下可用半表；旧四项回归仍独立通过。
  - `E1403-T4 内部 Agent 摘要`：以受限子上下文驱动策略 client，观察子位置、提示词、token/usage、失败/取消收尾；禁止装配自行取 client。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：⑥c `E.16.01` 用生产运行路径复验 T1 的按激活边正式发布与读取、T2 的缓存命中后恢复及 `cached` 状态、T4 的真实子执行及事件。没有全套权限、位置和副数据则不复用。
- 完成标志：本叶六个文件与四个用例一起验证；生产发布、缓存状态和总组装分别依 ⑥c、⑦ 验收。
