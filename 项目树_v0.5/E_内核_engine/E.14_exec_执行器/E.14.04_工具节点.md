# E.14.04 工具节点

| 项 | 内容 |
|---|---|
| 编号 | E.14.04 |
| 类型 | 实施 |
| 上级 | E.14 exec 执行器 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | 引03；P.09 K282（最终参数校验与错误断言修复） |
| 最后修改 | 2026-12-04 |

## 1. 职责
工具节点：两种用法——作为**端点**连到 Agent 的 `tools`，让 Agent 自己决定调用；或者**直接调用**一次，把结果输出给下游。

## 2. 不做什么
- 不实现工具或 MCP 客户端，不在节点内建审批流、账本、限流器或全局缓存

## 3. 继承的上级约束
⑥a 在资源之后、分支之前领取；执行器、运行上下文和测试替身以 `E.14.15` 为准。只读 `schema/builtin/nodedefs/工具.yaml`，调用遵守 `E.11.01`、`E.11.02`、INV-09、INV-14。

## 4. 接口
| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `tool` | tool_ref | builtin:search | 内联 |
| `risk` | enum：L0–L3 | 取工具声明 | 只能调高（内联显示） |
| `rate` | integer 1–120 | 10 | 每分钟上限，只能比全局配置更小 |
| `args` | object，`schema_from: param:tool` | {} | 直接调用时的参数。结构取自所选工具的入参 schema，按 `C.03.02` §5 展开成子参数，每个子参数都能接线；值里也可以用 `{{inputs.request.字段}}` 引用输入 |
| `result_type` | type_ref | 任意 | 直接调用时结果的类型 |
| `trim` | enum：relevant / head / none | relevant | — |
| `keep_pointer` | boolean | true | kernel 锁 |

输入：`request`（任意）；`args` 每个子参数一个动态输入端口（`dynamic_ports: {from_param: args}`）。输出：`endpoint`（工具端点@1）、`result`（$T）。

## 5. 行为
1. 声明 `Caps.Tools`，不申请模型能力；用 `HasOutput` 查询冻结图的出边。只接 `endpoint`：查工具定义，输出 `{tool, risk, schema_ref, rate}`，不发调用；只接 `result`：直接调用一次；都接：同时给端点和这一次调用的结果；都不接：不触发调用。使用实际选定 ID（未填就是 `builtin:search`）；需要端点或结果而未注册时明确失败。M1 内置 `builtin:ws_read` 只能显式选择，不能作为回退。
2. 直接调用先按所选工具的 `Input` 展开子参数（`C.03.02` §5；复用 `engine/schema` 的属性名与端口名映射）。未接线项取实例 `args` 并解析其中 `{{inputs.request.字段}}`；有接线的项直接用上游 JSON 值，保留数值、布尔等类型，不改图中保存的参数。用最终参数和参与输入的污染标记调用运行上下文提供的 `tools.Handle`（端点只读 `Def()`；直接调用走 `Call`），不绕过句柄直接调 `Impl.Invoke`。
3. 端点和直接调用使用相同的有效策略：风险不得低于工具声明；速率不超过节点与全局两者中较低的上限。授权 actor 为 `runtime/node:<id>`，按节点所在位置判定。直接调用按 `E.14.15` 给 `ToolOpts`：Scope 为空、MinRisk 为风险下限、Rate 只收紧、Trim 带裁剪策略并保留原文指针；运行环境不能落实限制时不发句柄。调用包装负责授权、幂等、意图、限流、裁剪和原文指针；按 `result_type` 输出结果并保留污染标记。节点不能把提高的风险只写进端点、却用较低等级执行。
4. 只有有效 L0 的直接调用且本运行已授权、安全可复用时才给缓存键。按 `E.14.15` 用 `exec.Key`，除有效参数和有序输入，还计入实际工具 ID、最终 args、出口模式、风险及裁剪等影响结果的条件。不能确认授权和本运行引用可见性时旁路；命中不能绕过授权。节点不实现 TTL 或缓存存储；默认 1 小时的过期策略由运行层消费，不在 ⑥a 造时钟。

## 5.1 最终参数校验（K282，R21 修复）

- 在 `Run` 与 `CacheKey` 共用的准备路径中，保留现有出口检查、能力门、工具ID/风险一致性检查；取得受限句柄后只取一次 `Def()` 并复制原始 `Input`。动态端口展开与最终参数验证使用同一份定义，不查 live 配置。
- 仅 `result` 模式组装直接调用参数：接线覆盖同名内联值，未覆盖项才解析 request 插值。组装出的最终 JSON 完整对象必须按原始 `Input` JSON Schema 验证后，才能进入 `Handle.Call` 或 `AuthorizeReuse`；两者使用被验证的同一份 JSON。不能用 UI 的 `ExpandedParam` 代替原 schema，不能强转字符串、把 null 当缺席、删未知字段、填默认值来让输入通过。
- 使用已登记的 `github.com/santhosh-tekuri/jsonschema/v6`；完整 JSON 解码保留数字精度。未声明 draft 时固定 Draft2020，明确声明的受支持 draft 按原意执行；无额外 format/content 断言或自定义关键字。本次每次准备局部编译，不建立全局缓存。
- 编译器注册固定内存 URI 的根资源，显式使用空 `SchemeURLLoader`，禁止未提供的 file/http/其他外部资源加载；同文档 `$defs`/`definitions` 引用允许。空/非法 JSON、非法 schema、未解析引用均返回错误，不补 `{}` 或 `true`。合法 boolean schema 按其语义验证，不因无法展开而免检；不能读磁盘、网络或环境来找 schema。
- 只接 `endpoint` 仍不组装/校验直接调用 args，不发 `Call`；两口都不接不查找工具。两口都接但最终 args 无效，返回 nil Outputs，不交付半个 endpoint。错误参数的缓存查询返回 `("", false)` 且 `AuthorizeReuse=0`、`Call=0`。本次不扩大 Ref 读取权限，不修改通用 `tools.Handle`、幂等/授权/意图/裁剪次序或结果类型校验。
- **既有 T5 错误预期裁决（G.02.03-R8）**：共享 fixture 的 request 是非nullable boolean，接线 null 不能成功。保留同一 null 样本，新增/改为 `user_input`、nil输出、Call=0 的严格断言；再用合法 false 承接原“未参与request污染不传播、参与输入污染传播、工具结果污染传播、接线覆盖无效内联”的全部正例断言，并核对调用次数。另加独立 nullable schema 接受 null 的正例，不改宽共享 boolean schema。T1–T6全部标识、其他断言保留，不删/跳测试。

## 6. 不变量
- 端点模式调用数为零；双输出不导致重复调用。M1 非 allow 不得进入工具实现、等待审批或产生成功结果。

## 7. 错误处理
- 工具未注册返回 `user_input`，文案含原 ID；不降级、不代选。调用失败保留 `tools.Error` 的类别。`deny`、`ask`、`propose` 在 M1 均为 `auth_denied`（K271）；人工审批在 M3，不用 M1 假审批冒充成功路径。
- 最终参数不符合原始 schema、工具定义无效或依赖未提供资源均返回 `user_input`，实际 `Handle.Call` 为零（取得受限句柄的查找不算实际调用）。缓存同类错误返回空键/false且不查询复用授权。错误显示可含工具ID及安全位置，不回显参数值、schema正文、外部URI或校验器原始错误内容；若保留cause，显示仍须安全。取得句柄的拒权保持 auth_denied；合法调用后工具自身错误和输出格式错误保留原分类。

## 8. 验收标准
1. 分别验证端点、直接调用及双输出，输入覆盖、污染传播及风险/速率约束可观察。
2. 测试用显式注册的内存工具；默认工具缺失、非 allow、非 L0 不可缓存均有反例，不依赖搜索服务、审批或 MCP。

### 实施卡
- 要建 / 要改的文件：`engine/exec/tool/tool.go`、`engine/exec/tool/tool_test.go`
- 不许碰的文件：`schema/`、`gen/`、`engine/tools/`、`engine/run/`、`engine/sched/`、其他包的实现及注册文件
- 测试用例：
  - `E1404-T1 端点`：只接端点，核对 ID、有效风险、可定位所选入参定义的 `schema_ref`、有效 rate，调用数为零；尝试降级不能得到较低风险，较宽的节点速率不能放宽全局限制；替身记录传入的风险下限和速率，而不是凭空模拟生产限流。
  - `E1404-T2 直接调用`：只接结果、同时接两口分别运行；每次恰好一次调用，核对最终 args、输入污染、结果类型与输出端口集合；两口均未接不调用。
  - `E1404-T3 缓存键`：同一 L0 工具与等价 JSON（对象键序不同）给相同键，改工具或最终参数则不同；改变出口模式或裁剪策略不得复用旧键；有效 L1–L3 或授权不确定时均旁路。
  - `E1404-T4 M1 授权拒绝`：给 L2 工具注入返回分类错误的 `tools.Handle`，分别模拟 deny、ask、propose；节点保留 `auth_denied`、无 `result`，不进入人工等待或重试。另测运行能力门拒绝：未取得句柄，Call 为零。底层授权前后不得 Invoke 的实现断言沿用 `E.11.01`，不从 exec 导入 authz。
  - `E1404-T5 参数展开与接线`：假的注册工具声明两个属性；一项接线上游数值覆盖内联值，另一项从 request 取值；按原属性名比对实际收到的 JSON；断线后恢复内联值。不连接 MCP。
  - `E1404-T6 缺省工具未注册`：只注册 `builtin:ws_read`、省略 tool；端点和直接调用分别报 `builtin:search` 未注册，两个工具的调用数均为零。
  - `E1404-T7 最终参数原始schema校验`：integer/minimum工具收到字符串、非nullable null、负数、非整数时 user_input且Call=0，合法值一次Call；覆盖required、enum、maximum/multipleOf、嵌套object/array/items、additionalProperties、组合约束与本地引用。动态接线、内联、request整值插值各有正反例；大整数边界不经float64失真，schema默认允许的额外属性不被擅自删/拒。
  - `E1404-T8 空值与模式边界`：按§5.1保留T5原null样本改严格拒绝、合法false保留全部污染/覆盖断言；独立nullable type数组/anyOf/oneOf正例允许null。未提供与null区分；接线合法覆盖坏内联，断线后坏内联拒绝；只endpoint不执行args、都不接不查找、双输出无效args不发布半结果。无法展开但合法schema的整块args仍受完整校验。
  - `E1404-T9 缓存前校验`：L0/permit允许也不能绕过最终参数与schema校验，无效时空键false、AuthorizeReuse=0且Call=0；合法才一次复用授权，Call仍为0；T3原策略、位置、stamp与无损数值回归全部保留。
  - `E1404-T10 无效schema与离线边界`：空schema、非法JSON、错误关键字类型、未解析本地引用、外部file/http引用均失败且Call=0；内嵌本地引用正例通过。file反例仅用t.TempDir自建合法schema，仍应拒绝外部读取；不访问真实网络/用户文件。Run/CacheKey都覆盖，错误不得回显敏感哨兵参数/schema/带凭据URI。
- 允许使用的依赖：标准库、`E.14.15` 接口及测试替身、`engine/schema`、`engine/tools` 的导出类型与接口、`gen`；原始参数校验允许已登记锁定的 `github.com/santhosh-tekuri/jsonschema/v6`（不修改go.mod/go.sum、不增依赖）。
- 禁止事项：`G.02.05` 全部；不改真实 nodedef、M1工具集合、通用Handle、其他执行器或检查工具；仅按R8收紧已裁决的错误断言，不能删测/跳测/放宽共享schema。
- 完成标志：本叶 T1–T10 全部通过（含原T1–T6及新增T7–T10），完整 `relay check E.14.04` ①–⑦、受影响包竞态与O.02/G.08门禁；非实施者独立评审后才由验证者合并，不以 no-build 交付。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-11-23 | `args` 的结构取自所选工具（`schema_from`），子参数能接线 | `P.09` K211 |
| 2026-11-27 | 按真实默认值、工具句柄和 M1 拒绝路径复查，审批留 M3；实施卡按 R24 重写，状态改为“已审” | `P.09` K276、K277 |
| 2026-12-04 | 状态改为冻结（⑥a `m1-exec-core` 合并提交 `6aa6961`） | `G.02.06-R21` |
| 2026-12-04 | 按R21重开已审：最终参数按原始工具schema校验且禁止外部加载；T5错误null成功断言按R8收紧，保留合法正例与原T1–T6，新增T7–T10 | `P.09` K282；独立核查F2与错误验收预期上报 |
| 2026-12-04 | 状态改为冻结（K282修复合并提交 `6344bbed7a61f830a65b008d5345bb1cf4dc7e40`） | `G.02.06-R21`；独立验证与15项评审全部通过 |
