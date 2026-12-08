# C.14 代码生成映射

| 项 | 内容 |
|---|---|
| 编号 | C.14 |
| 类型 | 实施 |
| 上级 | C 契约层 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | 引01§4；`P.09` K102、K293、K443、K444、K446、K447 |
| 最后修改 | 2026-12-08 |

## 1. 职责
定义 `schema/` 到 Go 代码和 TypeScript 代码的生成规则，特别是生成器处理不好的情况（判别联合、可空、开放对象）怎么办；实现生成器 `tools/gen`。生成流程和生成物清单见 `G.16`。本叶子是 `tools/gen` 唯一的负责叶子；令牌、主题、图标、布局常数、快捷键等源文件出现后，由本叶子统一生成并校验。

## 2. 工具与输出
生成器是自研的 Go 程序 `tools/gen`（一个 `package main`），读 `schema/*.schema.json`、`schema/builtin/` 和 `design/`，同时输出 Go 和 TS/CSS；不用第三方生成工具，不依赖 Node（`P.09` K234、K303）。`go run ./tools/gen` 一次生成下表全部文件；`tokens` 子命令生成令牌/主题并校验 `schema/builtin/layout.yaml` 与 `design/tokens.css` 的对应令牌；`icons` 子命令生成图标表；`fonts` 子命令在字体源文件出现前报"还没有源文件"并以 1 退出。

| 输出 | 内容 |
|---|---|
| `gen/types.go` | 全部 schema 类型（§3）、`ApplyDefaults` |
| `gen/union.go` | 判别联合的解码、`DecodeAs`（§4） |
| `gen/consts.go` | 常量（§5.2） |
| `gen/tables.go` | 数据表与状态机转换函数；布局常数 `LayoutTable` 与 `Layout` | §5.3 |
| `web/src/lib/protocol/generated/types.ts` | 全部 schema 类型、`withDefaults…`；与类型同名的常量对象（`RunStatus.Done`） | §3、§5.2 |
| `web/src/lib/protocol/generated/consts.ts` | 与类型不同名的常量对象：`Ev`、`ErrCode`、`DiagCode`、`Act`、`SseControl`、`NodeType` | §5.2 |
| `web/src/lib/protocol/generated/tables.ts` | 数据表（`AUTHZ_MATRIX`、`SHORTCUTS` 等）与转换函数；布局常量 `LAYOUT` | §5.3 |
| `web/src/lib/protocol/generated/wire.ts` | 前端字段映射表 `WIRE_TYPES`（§5.1，按类型） |
| `web/src/lib/i18n/generated/messages.ts` | `ERRORS`、`ASSIGN`（`W.10` §4.5） |
| `web/src/styles/tokens.css` | 设计令牌副本（源 `design/tokens.css`，`U.02-R1`） |
| `web/src/styles/themes.css` | 四套配色 × 浅色 / 深色的主题样式（源 `design/themes/*.css`，`U.03.05` §4） |
| `web/src/styles/themes.ts` | `THEMES` 列表与 `DEFAULT_PALETTE`（`U.03.05` §4、`W.02.03` §4.3） |
| `web/src/styles/icons.ts` | 图标表 `ICONS`、`IconName`、`IconShape`、`ICON_FALLBACK`（源 `design/icons/`，`U.08-R2`、`W.08.01` §4.2） |

Go 包名 `gen`（`github.com/mio-cc/anywhere-door/gen`）。Go 输出经 `go/format` 格式化；每个文件第一行是生成标记（`G.04.03`）。

## 3. 映射规则
| JSON Schema | Go | TS |
|---|---|---|
| `object` + `properties`（`additionalProperties: false`） | `struct`，字段按名字排序 | `interface` |
| 开放对象（`"x-open": true`，`C.01-R19`） | `map[string]json.RawMessage` | `{ [key: string]: unknown }` |
| 只有 `additionalProperties: <schema>`、没有 `properties` 的对象 | `map[string]T` | `{ [key: string]: T }` |
| `array` | `[]T` | `T[]` |
| `$ref: Ulid` | `type Ulid string` | `type Ulid = string & { readonly __brand: "Ulid" }` |
| `$ref: Timestamp` | `type Timestamp struct{ time.Time }`，`MarshalJSON` 输出 UTC 毫秒 `2006-01-02T15:04:05.000Z`，`UnmarshalJSON` 接受 RFC 3339 并转成 UTC | `string` |
| 其他字符串 `$defs`（带 `pattern`） | `type X string` | `type X = string` |
| 具名枚举（`$defs` 里的 `enum`） | `type X string` + 常量（§5.2） | 字符串字面量联合 + 同名常量对象 |
| 属性里的内联枚举、`const` | `string` | 字面量联合 / 字面量 |
| `integer` / `number` / `boolean` / `string` | `int64` / `float64` / `bool` / `string` | `number` / `number` / `boolean` / `string` |
| `type: [string, number]` | `json.RawMessage` | `string \| number` |
| 没有类型约束（`{}`、只有 `description`） | `json.RawMessage` | `unknown` |
| `anyOf: [X, {type: null}]` | `*X`，必填时不加 `omitempty` | `X \| null` |
| 可选字段 | 一律指针（`*T`）+ `omitempty`；`json.RawMessage` 不加指针 | `?:` |
| 带 `default` 的可选标量字段 | `ApplyDefaults()` 把空指针设为默认值 | `withDefaults<类型>(v)`：`{ 字段: 默认值, ...v }` |
| 内联的对象 | 具名类型：所在类型名 + 字段名（`Note.size` → `NoteSize`），数组元素再加 `Item`，映射的值加 `Value` | 同名 `interface` |
| `$ref` 指到 `properties` 里（`graph.schema.json#/$defs/Note/properties/size`） | 那个位置的类型（`NoteSize`） | 同左 |
| `$ref: "#"` | 本文件的根类型 | 同左 |
| `allOf` 里只有 `$ref` 的项 | 把被引用对象的字段合并进来，本对象写的同名字段优先 | 同左 |
| 判别联合 | §4 | §4 |
| 其他 `allOf` / `if` / `then`、`oneOf`、`not`、`propertyNames` 等 | 只用于校验，不影响类型 | 同左 |

`$defs` 的名字全部 schema 文件里唯一；有根结构的文件，根类型名写在 `schema/builtin/aliases.yaml` 的 `roots`（`graph.schema.json` → `Graph` 等）。生成器发现重名（含内联类型名）、根类型名没登记、遇到表里没有的写法时，报出位置并失败，不猜。

## 4. 判别联合
Op 的 `payload`、事件的 `data`、`MessageBlock`、`MessageRef`、`NodeDef.impl` 都是"按某个字段取值决定结构"。
- **C.14-R1** schema 里统一写成：外层对象有判别字段（`kind` 或 `type`），`allOf` 里每个取值一条 `if: {required: [kind], properties: {kind: {const: "x"}}}`，`then` 是以下两种之一（同一个联合只用一种）：
  - **字段联合**：`then: {properties: {payload: {$ref: "#/$defs/PayloadX"}}}`（`then` 里可以还有别的约束，如事件的 `seq`、`required: [loc]`）：判别字段在外层，只有一个字段（`payload`、`data`）随取值变；
  - **整体联合**：`then: {$ref: "#/$defs/BlockX"}`：整个对象随取值变。
  分支定义的名字照各 C 文档（`PayloadAddNode`、`DataNodeState`、`BlockGraph`、`RefNode`、`ImplBuiltin`）。不满足这个形状的 `if/then` 只用于校验（如 `Expiry`、`DataNodeState` 里按 `to` 约束 `cause`）。
- **C.14-R2** Go：
  - 判别字段是内联枚举时生成具名类型：所在类型名 + 字段名（`RunEventKind`、`MessageBlockKind`、`ImplType`）；已经是具名枚举的（`OpKind`）照用。
  - 字段联合：外层是普通 `struct`，联合字段是 `json.RawMessage`；生成 `func (v *Op) DecodePayload() (any, error)`（按判别值解出 `*PayloadX`；事件为 `DecodeData`）。
  - 整体联合：`type MessageBlock struct { Kind MessageBlockKind; Raw json.RawMessage }`，`MarshalJSON` 原样输出 `Raw`，`UnmarshalJSON` 保存原文并读出判别值；生成 `Decode() (any, error)`。
  - 通用函数 `func DecodeAs[T any](raw json.RawMessage) (*T, error)`：严格解码（不认识的字段报错）。不认识的判别值返回错误，不崩溃（`C.01-R18`）。
- **C.14-R3** TS：生成真正的判别联合，`switch (op.kind)` 时各分支自动收窄：字段联合是 `OpCommon & ({ kind: "add_node"; payload: PayloadAddNode } | …)`（`OpCommon` 是去掉判别字段和联合字段的外层），整体联合是 `BlockGraph | BlockProposal | …`；事件流同理（`RunEventCommon` 含合并进来的 `Event` 字段，本流必填的 ID 为必填）。
- **C.14-R4** 往返测试：Go 侧在本叶子做——第 4 片全部合法向量和合法示例、内置资产，逐条"解码 → 联合解码 → 编码"与原文语义相同，所有联合的所有分支都覆盖；TS 侧（Go 编码 → TS 解码 → TS 编码）等前端测试框架就绪后在 `W.04.03` 做（`P.09` K234）。

## 5. 命名
- **C.14-R5** Go 类型名 = `$defs` 名或 `aliases.yaml` 登记的根类型名；字段名由 snake_case 转 PascalCase，缩写按 Go 习惯：`id`→`ID`、`ids`→`IDs`、`url`→`URL`、`http`→`HTTP`、`json`→`JSON`、`mcp`→`MCP`、`llm`→`LLM`、`api`→`API`、`ui`→`UI`、`sse`→`SSE`。TS 类型名同 Go，字段名保持 snake_case（`W.04.03` 转换）。
- **C.14-R6** 常量命名：事件 `EvNodeState`（`node.state`）、Op `OpAddNode`、错误码 `ErrCodeGraphConflict`、诊断码 `DiagV09`、动作 `ActOpAddNode`（`tool.L0` → `ActToolL0`）、SSE 控制帧 `SseResync`、`SseShutdown`、节点类型 `NodeTypeResource`；其他具名枚举为类型名加取值（`RunStatusDone`）。名字由取值按 `.`、`_`、`-`、`:` 切开后各段首字母大写拼成，Go 套用 R5 的缩写，TS 不套（`Ev.LlmCall`）。TS 里同名常量对象：`Ev.NodeState`、`OpKind.AddNode`、`ErrCode.GraphConflict`、`DiagCode.V09`、`Act.OpAddNode`、`SseControl.Resync`、`NodeType.Resource`；其他枚举的常量对象与类型同名，如 `RunStatus.Done`（`W.04.04-R7`，`P.09` K85）。Go 的事件常量按流取类型（`EvNodeState RunEventKind`），三条流的事件名不能重名。
- **C.14-R7** 中文枚举值（节点类型名）生成常量时用拼音或英文别名，表定义在 `schema/builtin/aliases.yaml` 的 `nodes`：`资源 → Resource`、`上下文装配 → ContextAssembly`、`扇出 → Fanout`、`汇合 → Join`、`聚合 → Aggregate`、`分支 → Branch`、`循环 → Loop`、`账本 → Ledger`、`人工 → Human`、`子图端口 → SubPort`、`子图引用 → SubRef`、`工具 → Tool`、`Agent → Agent`。属性里的其他中文内联枚举（`category`、`group`）不生成常量。

### 5.1 前端字段映射表（`P.09` K84）
前端在 `lib/protocol/mapping.ts` 把 snake_case 字段名转成 camelCase（`W.04.03`）。哪些位置的值不能转换，由生成器从 schema 算出，前端不手写名单：
- **C.14-R8** `tools/gen` 输出 `generated/wire.ts`：**按类型**列出每个结构类型和判别联合的每个字段的值怎么转换（`WIRE_TYPES`、`WireTypeName`、`WireNode`），不按字段名汇总——同一个字段名在不同类型里含义不同（`Node.params` 是开放对象、`NodeDef.params` 是参数定义表；`Mandate.overrides` 是结构、`SubgraphRef.overrides` 是映射），按名字取最保守的一种会让结构里的 snake_case 字段不转换（`P.09` K235，取代 K84 的按名字汇总）。字段的写法：`"raw"`（值整体原样：标量、开放对象、没有类型约束、值都不用转换的数组或映射）、`{t: 类型名}`、`{list: …}`、`{map: …}`（键是数据、原样，值按 …）；判别联合另写 `union: {disc, field?, branches}`，有 `field` 的是字段联合（`payload`、`data` 的值按 `disc` 的取值查分支类型），没有的是整体联合。
- **C.14-R9** 生成器检查每个字段名都能无损往返 `snake_case → camelCase → snake_case`：`C.01-R4` 之外，再拒绝"下划线后面紧跟数字"（`x_2`）和连续下划线（`a__b`）。不满足时生成失败。

### 5.2 常量
来源：每个具名枚举（`$defs` 里的 `enum`）；三条事件流根上的 `kind` 枚举（`Ev`）；`schema/builtin/aliases.yaml` 的 `nodes`（`NodeType`）；`schema/builtin/sse_control.yaml`（`C.06.01` §4 的两种控制帧，`SseControl`）。生成的常量名之间、和类型名之间重名时生成失败。

### 5.3 数据表
| 来源 | Go | TS |
|---|---|---|
| `container_rules.yaml` | `ContainerRules []ContainerRule` | `CONTAINER_RULES` |
| `widget_map.yaml` | `WidgetRules []WidgetRule` | `WIDGET_MAP` |
| `category_map.yaml` | `Categories`、`CategoryRules []CategoryRule` | `CATEGORY_MAP` |
| `aggregate_ops.yaml` | `AggregateOps map[string]string` | `AGGREGATE_OPS` |
| `authz_matrix.yaml` | `AuthzRows []AuthzRow`（每行 `Actions []Action`、`Levels [5]AuthzCell`，格是判定或 `{If, Then, Else}`）、`AuthzFixed map[Action]ActorKind`、`AuthzOpActions map[OpKind]string` | `AUTHZ_MATRIX` |
| `state_machine.yaml` | `RunCanTransition(from, to RunStatus) bool`、`RunIsTerminal`、`NodeCanTransition`、`NodeIsTerminal` | `STATE_MACHINE`、`runCanTransition`、`runIsTerminal`、`nodeCanTransition`、`nodeIsTerminal` |
| `shortcuts.yaml` | —（只给前端） | `SHORTCUTS` |
| `layout.yaml` | `LayoutTable`、`Layout` | `LAYOUT` |

Go 侧按固定结构读这些 YAML，不认识的键报错；`authz_matrix.yaml` 里的动作、Op 种类、actor 必须是枚举里的值，状态机里的状态必须是 `RunStatus` / `NodeState` 的值，`shortcuts.yaml` 非空且每项必填 `id`、`keys`、`layer`、`label`、`group`（`id` 唯一、`layer ∈ {global, canvas, nest, composer}`、`keys` 符合 `W.02.04` §5.1 修饰键顺序与物理键语法、同层组合不冲突、不占 `U.13.04-R2` 保留键、非 `composer` 层单键不能 `in_input: true`），否则生成失败；`label` 在 `W.10` 文案表中的存在性由 `W.02.04`（`W0204-T2`）在写入 `shortcut.*` 文案时逐条校验。布局表也按固定结构严格读取：键必须恰好是 `node_w`、`node_w_sm`、`head`、`pad`、`row`、`widget`、`widget_area`、`groove`、`thumb`、`foot`、`grid`、`port`、`port_hit`、`snap_r`、`edge_hit`、`note_w`、`note_h`、`max_widgets`、`compact_types`、`tidy`、`place`；数值字段必须是非负整数，`compact_types` 不得重复，`tidy` 恰好含 `gap_x`、`gap_y`、`band`、`wrap_over`、`wrap_cols`，`place` 恰好含 `gap_x`、`gap_y`、`scan_max`。Go 输出为 `LayoutTable` 类型和 `Layout` 变量，TS 输出为 `LAYOUT` 常量，字段值保持 YAML 数值，不在生成物里写第二份常数。`go run ./tools/gen tokens` 与默认生成都必须校验布局表中 7 个令牌映射：`node_w`/`--hx-node-w`、`node_w_sm`/`--hx-node-w-sm`、`head`/`--hx-node-head`、`row`/`--hx-node-row`、`widget`/`--hx-node-widget`、`grid`/`--hx-grid`、`port`/`--hx-port`；CSS 值只允许带 `px`，去掉单位后必须与 YAML 整数完全相等，否则指出键名并失败。TS 侧照 YAML 原样输出（`as const`，键不转换，只有 `lib/protocol` 读它们，`W.04.04-R1`）。

### 5.4 布局常数与向量资产（`P.09` K102、K293、K443）
- 唯一源文件：`schema/builtin/layout.yaml`。它是严格 YAML 映射，字段集合和类型按 §5.3 固定；生成器不得静默忽略未知字段或缺省字段。
- `tools/gen` 输出 Go `LayoutTable`（字段类型为 `int64`、`[]string`、嵌套 `LayoutTidy`、`LayoutPlace`）和导出变量 `Layout`；输出 TS `LAYOUT`，使用 `as const`，键保持 snake_case。`web/src/lib/protocol/index.ts` 转发 `LAYOUT`，其他前端代码只从该入口读取。
- 默认 `go run ./tools/gen` 和 `go run ./tools/gen tokens` 都调用同一布局读取 / 校验函数；`tokens` 还读取 `design/tokens.css`，比较 `node_w`、`node_w_sm`、`head`、`row`、`widget`、`grid`、`port` 与 `--hx-node-w`、`--hx-node-w-sm`、`--hx-node-head`、`--hx-node-row`、`--hx-node-widget`、`--hx-grid`、`--hx-port`。CSS 值必须是带 `px` 的整数，去掉单位后逐项相等；错误必须指出 YAML 字段和令牌名。
- `schema/examples/layout_vectors.json` 是跨前后端共享的布局输入 / 期望资产，由 C.14 只做 JSON 形状、名称唯一、字段完整和数值合法性检查；宽高、端口和控件结果的几何算法验收由 `W.06.10` 与 `E.17.02` 读取同一文件完成。每个向量至少包含 `name`、`def`、`node`、`expect`；`expect` 必须包含 `w`、`h`、`in`、`out`、`widgets`，数组元素为字符串，`w/h` 为非负整数。
- 本修复不改变 `show_if_vectors.json` 的归属，不实现几何函数，不把 K299 的 `cause` 枚举提升合并进来。

### 5.5 设计令牌、主题与图标（`P.09` K303）
- 令牌与主题（`go run ./tools/gen tokens` 及默认 `go run ./tools/gen`）：读 `design/tokens.css` 与 `design/themes/{paper,graphite,whale}.css`，检查 4 套配色 × 明暗共 8 组全部定义 `U.03.05` §5 与 `U.03.01` 颜色令牌、主题文件不定义非颜色/阴影令牌（`U.03.05-R6`）、对比度满足 `U.03.05-R3`（`text-1..3`/`accent-strong`/`ok`/`danger`/`wait`/`model` 在 `bg-1`/`bg-2` ≥ 4.5:1，在 `bg-4` 上 `text-3` ≥ 4.0:1 其余 ≥ 4.5:1；`primary-fg` 在 `primary` ≥ 4.5:1；8 种 `type-*` 与 6 种 `mark-c1..c6` 在 `bg-3` ≥ 3.0:1）及 `accent` 与 `model` HSL 色相差 ≥ 35°（K303）；同时调用布局表校验，检查 `layout.yaml` 中 7 个与 CSS 令牌对应的整数值（比较前去掉 `px`）；校验通过后生成 `web/src/styles/tokens.css`、`web/src/styles/themes.css`、`web/src/styles/themes.ts`。
- 图标表（`go run ./tools/gen icons` 及默认 `go run ./tools/gen`）：读 `design/icons/*.svg`、`design/icons/node/*.svg` 与 `schema/builtin/aliases.yaml`（13 个原子节点按别名换回中文名，`node/Extension.svg` 映射为 `扩展`）；检查 `U.08-R1`、`R4`（`viewBox="0 0 16 16"`、只允许 `path`/`circle`/`rect`/`line`/`polyline` 五种形状、禁止 `<script>`/`style`/`on*`/外链、非 `solid` 图标禁止颜色 `fill`），生成 `web/src/styles/icons.ts`（`IconShape`、`ICONS`、`IconName`、`ICON_FALLBACK`）。
- 布局常数（`go run ./tools/gen`）：读 `schema/builtin/layout.yaml`，按 §5.3 生成 `gen/tables.go` 的 `LayoutTable` / `Layout` 与 `web/src/lib/protocol/generated/tables.ts` 的 `LAYOUT`；`web/src/lib/protocol/index.ts` 必须转发 `LAYOUT`。布局数据是唯一来源，任何前端几何代码不写重复的布局数值。


## 6. 不允许
- 手改任何生成文件（`G.02.05-R1`）。生成结果不满意时，改 schema 或改生成工具。
- 在 `gen/` 以外重复定义与 schema 相同的结构（`G.02.05-R2`）。内部需要额外字段时用组合（嵌入生成的类型），不复制。

## 7. 验收标准
1. `make gen` 两次结果完全相同（确定性）。
2. 所有判别联合的往返测试通过（Go 侧，R4）。
3. CI 里 `make gen && git diff --exit-code` 通过。

### 实施卡
- 要建 / 要改的文件：`tools/gen/main.go`、`tools/gen/generate.go`、`tools/gen/tables.go`、`tools/gen/tables_test.go`、`tools/gen/tokens.go`、`tools/gen/assets_test.go`、`schema/builtin/layout.yaml`、`schema/examples/layout_vectors.json`、`internal/app/assets/schema/builtin/layout.yaml`、`gen/tables.go`、`web/src/lib/protocol/generated/tables.ts`、`web/src/lib/protocol/index.ts`
- 说明：本次只补布局源资产、布局表生成和布局令牌一致性校验；生成物由 `go run ./tools/gen` 产出并提交，不手写（`G.02.05-R1`）。`tools/gen/main.go` 的 `tokens` 子命令与默认生成路径共用布局校验；`web/src/lib/protocol/index.ts` 只新增 `LAYOUT` 转发，保留已有 `SHORTCUTS` 转发；`design/tokens.css` 只读校验，不改值。`layout_vectors.json` 只由本叶提供并校验结构，几何结果由 W.06.10 / E.17.02 使用同一资产验收。`internal/app/assets/schema/builtin/layout.yaml` 是 B.06.00 的同步副本，只允许逐字节复制 `schema/builtin/layout.yaml`，不改资产同步测试、嵌入代码或其他 `internal/` 文件。
- 不许碰的文件：`engine/`、`internal/` 中除逐个列出的 `internal/app/assets/schema/builtin/layout.yaml` 外的文件、`cmd/`、`tools/relay/`、`tools/build/`、`tools/schemacheck/`、`schema/*.schema.json`、`schema/builtin/` 中除 `layout.yaml` 外的文件、`schema/examples/` 中除 `layout_vectors.json` 外的文件、`web/src/` 中除逐个列出的生成物和 `web/src/lib/protocol/index.ts` 外的文件、`design/tokens.css`、`gen/` 中除 `gen/tables.go` 外的文件。
- 测试用例：
  - `C14-T1 确定性`：默认生成两次逐字节相同，并与仓库生成物相同（保留既有测试）。
  - `C14-T2 往返`：既有 schema 联合往返测试继续通过，不改变既有向量（保留既有测试）。
  - `C14-T3 黄金文件`：既有 testdata 黄金文件继续通过（保留既有测试）。
  - `C14-T4 命名与拒绝`：既有命名和拒绝测试继续通过（保留既有测试）。
  - `C14-T5 状态机`：既有状态机表测试继续通过（保留既有测试）。
  - `C14-T6 字段映射表`：既有字段映射测试继续通过（保留既有测试）。
  - `C14-T7 数据表与文案`：既有数据表和文案测试继续通过（保留既有测试）。
  - `C14-T8 令牌与主题生成`：既有令牌、主题和图标资产测试继续通过（保留既有测试）。
  - `C14-T9 图标生成与校验`：既有图标生成测试继续通过（保留既有测试）。
  - `C14-T10 快捷键表生成`：既有快捷键表生成测试继续通过（保留既有测试）。
  - `C14-T11 布局表严格解析`：合法 `layout.yaml` 生成 `gen.Layout` / TS `LAYOUT`；缺字段、未知字段、负数、重复 `compact_types`、`tidy` / `place` 子键缺失或多余时生成失败。
  - `C14-T12 布局向量资产`：`layout_vectors.json` 每项有唯一 `name`、`def`、`node`、`expect`，`expect.w/h` 为非负整数、`in/out/widgets` 为字符串数组；缺字段、重复名称、非法类型或非法 JSON 时生成失败。
  - `C14-T13 布局令牌一致性`：`tokens` 子命令和默认生成都检查 7 个布局令牌；任一 `--hx-node-*`、`--hx-grid`、`--hx-port` 不一致时失败，并指出 YAML 字段、CSS 令牌和两边数值。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - TS 侧往返（R4）：`W.04.03`。
  - 布局向量的几何结果：`W.06.10`、`E.17.02`；本叶只提供共享资产和生成出口。
- 允许使用的依赖：标准库、`github.com/goccy/go-yaml`（`G.10` 已登记）。
- 禁止事项：`G.02.05` 全部；不得修改 `schema/*.schema.json`、不得手写生成物、不得把几何算法实现进生成器。
- 完成标志：`relay check C.14` 七项通过；C14-T1–T13 通过；生成物无漂移；独立评审通过。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-11-23 | §2 加前端字段映射表；R6 补 TS 常量对象名；新增 §5.1（R8、R9） | `P.09` K84、K85（写 `W.04.03`、`W.04.04` 时发现映射规则和 TS 常量名没有定义） |
| 2026-11-23 | §2 数据表补布局常数 `layout.yaml` | `P.09` K102（第 7 棒） |
| 2026-11-23 | §3 开放对象按 `x-open` 标记识别 | `P.09` K202 |
| 2026-11-23 | 第 5 片开工前复查：生成器改为自研（不用 `go-jsonschema`、`json-schema-to-typescript`）；§3 写全映射规则（可选字段一律指针、`Timestamp` 包装类型、内联类型命名、`$ref` 到属性）；§4 按实际 schema 的 `if/then` 写法写两种联合；§5.2 常量来源（新增 `sse_control.yaml`）、§5.3 数据表；R8 联合字段名按结构处理；Go 侧往返在本叶子，TS 侧在 `W.04.03`；实施卡按 `G.02.06-R24` 重写；状态改为"已审" | `P.09` K234 |
| 2026-11-23 | R8 改为按类型生成字段映射表（`WIRE_TYPES`），不按字段名汇总；`C14-T6` 相应改 | 第 5 片实施中检查生成结果：按名字汇总让 `budget`、`usage`、`params`、`ui`、`overrides`、`note` 里的结构字段不转换；`P.09` K235 |
| 2026-11-24 | 状态改为"冻结"：第 5 片 squash 合并进代码仓库 `main`，提交 `209a9b940d6f17d5c03b87805c36770440ba7854`（`G.02.06-R21`） | `relay check` 七项通过；评审 9 条全部符合；按 `G.08-R3` 由验证者合并 |
| 2026-11-26 | 按 K234 / K303 改回"已审"：补齐令牌/主题（`design/tokens.css`、`design/themes/*.css`）、图标（`design/icons/`）与快捷键表（`schema/builtin/shortcuts.yaml`）的生成与测试（`C14-T8`–`T10`） | 第 ⑨a 片 `m1-web-assets` 前置生成物落地；`P.09` K303 |
| 2026-11-27 | 状态改回"冻结"：第 ⑨a 片 `m1-web-assets` squash 合并进代码仓库 `main`，提交 `dda3280ba7d936dfe7c2301abedb75f997013b55`（`G.02.06-R21`） | `relay slice` 与全量检查通过；三轮独立评审 22 条全部符合/已处理；Codex 合并并删分支 |
| 2026-12-08 | 按 K443 重开为“已审”：补齐 `layout.yaml` / `layout_vectors.json`、`LayoutTable` / `Layout` / `LAYOUT` 生成、`tokens` 布局令牌一致性检查及 C14-T11–T13；C.14 只校验布局资产和生成出口，几何算法仍归 W.06.10 / E.17.02 | `P.09` K443；解除 W.06.10 的契约前置阻塞 |
| 2026-12-08 | 状态改为“冻结”：修复片 `m1-layout-contract` squash 合并进代码仓库 `main`，合并提交 `ea6aa9a`（`G.02.06-R21`） | 片级 `relay slice`、独立评审和合并前 gates 全部通过；C14-T1–T13、资产副本和生成物检查均通过 |
| 2026-12-08 | 按 K446 更新 `layout_vectors.json` 的 Agent 缺省向量，使其与当前冻结的 Agent NodeDef（5 个输入、4 个常用参数）一致；C.14 仍只校验资产结构，几何结果由 W.06.10 / E.17.02 验收 | `P.09` K446；关闭 W.06.10 Q85 的向量冲突，不改变布局算法或 NodeDef |
| 2026-12-08 | 按 K447 统一 Agent 向量的控件顺序为生成 NodeDef map 的稳定键序 `instruction`、`lifecycle`、`output_schema`、`rolecard`；C.14 仍只校验资产形状，不改生成器或 NodeDef | `P.09` K447；关闭 W.06.10 T2 的顺序冲突 |
| 2026-12-08 | 按 K448 重开修复片：同步 `layout_vectors.json` Agent widgets 为 `instruction`、`lifecycle`、`output_schema`、`rolecard`，不改 NodeDef、生成器或其他布局资产 | `P.09` K448；关闭 W.06.10 T2 资产顺序冲突 |
| 2026-12-08 | 状态改为“冻结”：布局向量顺序修复片 `m1-layout-vector-fix-2` squash 合并进代码仓库 `main`，合并提交 `27a52bb`（`G.02.06-R21`） | C.14 第四轮独立评审、片级 `relay slice` 和合并前门禁均通过；Agent 向量控件顺序与生成 NodeDef 稳定键序一致 |