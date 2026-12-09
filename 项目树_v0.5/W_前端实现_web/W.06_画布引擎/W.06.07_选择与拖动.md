# W.06.07 选择与拖动

| 项 | 内容 |
|---|---|
| 编号 | W.06.07 |
| 类型 | 实施 |
| 上级 | W.06 画布引擎 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 设13（选择、拖动）；设17 R3、R4、R6、§4（事件委托）；demo `设计规范_v0.3/src/25_pointer.js`；demo v0.5 `25_pointer.js`（`onDown`、`startDrag`、`frame`、`onUp`、`under()` 按坐标取元素、节点库放下） |
| 最后修改 | 2026-12-09 |

## 1. 职责
画布上的指针路由和"选、拖、放"：`pointerdown` 时判断进入哪种指针模式（平移 / 拖动 / 框选 / 拖线 / 交给控件），单击、加选、框选、单击空白取消选中，拖动节点和便签（吸附网格、对齐参考线、拖到边缘自动平移、`Esc` 取消），单击缩略图预览、双击进入或打开属性、双击空白快速添加，右键菜单的目标判断，从节点库拖到画布上放下，以及 `cmd.addNode`。

## 2. 不做什么
| 不做 | 归谁 |
|---|---|
| 平移、缩放本身 | `W.06.02`（本文判断模式后调 `vp.panBy`） |
| 拖线、断线、连线悬停按钮 | `W.06.08`（本文在按到端口时把指针交给它） |
| 键盘选择（`Tab`、`Ctrl+A`、方向键、`Esc` 的分发） | `W.06.09`（它调本文的 `pointer.cancel`、`drag.moveBy`、`sel.set`） |
| 节点上控件的输入 | `W.06.03` |
| 预览浮层、进入子图的转场 | `W.06.13`（本文调 `nest.peek`、发 `nav.enter`） |
| 选中的存放 | `W.03.03`（本文调 `ui.actions.select`） |
| 菜单、快速添加面板的界面 | `W.07.11` |
| 节点库的拖出与"最近"记录 | `W.07.02` |

## 3. 继承的上级约束
`W.06` §4.2（`cmd.addNode`）、§4.4（`PointerApi`、`SelectionApi`、`DragApi`）、§6.2（`input`、`overlay` 阶段）、§6.5、§6.6、`W.06-R3`、`R6`；`W.01-R11`；`W.03.03` §4、§6.2、§9；`W.05` §4.1、§6.8；`C.02.05`（`Pos` 为整数）；`C.05.02`（`move_nodes`、`update_note`、`add_node`、`connect`、`disconnect`）；`C.05-R3`；`U.05-R4`；`U.10.01-R6`、`R7`；`U.10.04` §1；`U.10.02` §1（`frozen` 不可拖）；`U.13.01`；`U.13.02` §1、§3；`U.13.05` §1；`U.13.06` §1、`R1`、`R7`；`U.17-R3`、`R4`、`R6`；`U.22-R7`；`U.14.05`；`P.09` K100。

## 4. 接口
```ts
// web/src/canvas/core/interact/pointer.ts —— 根元素上唯一的一组指针监听
export function createPointer(ctx: EngineCtx): PointerApi & { dispose(): void };
export function classifyDown(e: PointerEvent, ctx: EngineCtx): DownIntent;     // 纯判断，便于测试
export type DownIntent =
  | { kind: 'ignore' }                                            // 控件、按钮、浮层：交给元素自己
  | { kind: 'pan' }
  | { kind: 'port'; ref: PortRef; dir: 'in' | 'out'; alt: boolean }   // 交给 W.06.08
  | { kind: 'node' | 'note'; id: Ulid; additive: boolean; onThumb: boolean }
  | { kind: 'edge'; id: Ulid; additive: boolean }
  | { kind: 'blank'; additive: boolean };

// web/src/canvas/core/interact/select.ts
export function createSelection(ctx: EngineCtx): SelectionApi & {
  marquee: { start(s: Pt, additive: boolean): void; move(s: Pt): void; end(): void; cancel(): void };
  dispose(): void;
};
export function marqueeHits(ctx: EngineCtx, worldRect: Rect): { nodeIds: Ulid[]; noteIds: Ulid[] };   // 相交即选中

// web/src/canvas/core/interact/drag.ts
export const DRAG_THRESHOLD = 3;          // 屏幕像素，小于它算单击
export const EDGE_PAN_ZONE = 24;          // 屏幕像素，进入画布边缘这么近开始自动平移
export const EDGE_PAN_MAX = 12;           // 每帧最多平移的屏幕像素
export function createDrag(ctx: EngineCtx): DragApi & {
  begin(ids: { nodes: readonly Ulid[]; notes: readonly Ulid[] }, s: Pt): void;
  move(s: Pt, alt: boolean): void;  end(): Promise<void>;  cancel(): boolean;
  dispose(): void;
};
export function guides(primary: Rect, others: readonly Rect[]): { x: number[]; y: number[] };   // 对齐参考线（U.10.01-R7）

// web/src/canvas/core/interact/drop.ts
export const PRESET_MIME = 'application/x-hx-preset';   // W.07.02 放进 dataTransfer 的 JSON：{type, params?, label?, tags?, meta?}（meta.preset，C.15-R1，K114）
export function createDrop(ctx: EngineCtx): { addNode: EngineCommands['addNode']; addNote: EngineCommands['addNote']; dispose(): void };
```
### 4.1 依赖
`W.06` §4.3 的 `EngineCtx`（`vp`、`geom`、`nodes`、`edges`、`lod`、`link`、`nest`、`emit`、`deps.newId`、`deps.t`）；`W.03.03` 的 `selectionOf`、`ui.actions.select`、`ui.getState().tool`；`W.05` 的 `OpsApi.dispatch`、`gesture`、`canConnect`；`@/lib/protocol` 的 `OpKind`（常量）。

## 5. 数据结构
```ts
type Active =                                            // 同一时刻只有一个（W.06 §7）
  | { mode: 'pan'; last: Pt }
  | { mode: 'press'; target: DownIntent; start: Pt }       // 按下还没超过阈值
  | { mode: 'drag'; start: Pt; startWorld: Pt; origin: Map<Ulid, Pt>; notes: Map<Ulid, Pt>; gesture: Gesture | null; moved: boolean }
  | { mode: 'marquee'; start: Pt; additive: boolean; hits: Set<Ulid> }
  | { mode: 'link' }                                       // 由 W.06.08 持有细节
  | { mode: 'control' };
```
`ctx.live`：拖动中节点和便签的实时位置（`W.06` §4.3），拖动结束且 store 已到最终位置后清空。

## 6. 行为

### 6.1 按下（`pointerdown`，用 `event.target` 判断，`W.06-R6`）
| 顺序 | 条件 | 结果 |
|---|---|---|
| 1 | 不是主键也不是中键 | 不处理（右键由 §6.6 处理） |
| 2 | 目标在 `[data-ctl]`、`button`、`[data-act]`、`.hx-node__ai`、`input`、`textarea`、`hx-canvas__ui` 的浮层里 | `ignore`（模式 `control`，直到松开） |
| 3 | 中键；或主键且（按住空格 `setTempPan(true)`、或 `ui.tool='pan'`） | `pan`（`U.13.02` §2） |
| 4 | 端口圆点（`.hx-port__dot`） | `port`：交给 `W.06.08`（只读、LOD 第 3 级时降为第 5 行的节点处理） |
| 5 | 节点 / 便签 | `node` / `note`；`additive` = `Shift` 或 `Mod`；`onThumb` = 目标在 `.hx-node__thumb` 里 |
| 6 | 连线热区（`.hx-edge__hit`） | `edge` |
| 7 | 其他（空白） | `blank`；`additive` = `Shift` |
- 进入 `pan`、`press` 后对根元素 `setPointerCapture`（`U.17-R6`）；`lostpointercapture` 当作松开处理，防止卡在某个模式里。
- 根元素获得焦点（`focus({preventScroll:true})`），让画布快捷键生效。
- 目标是 `[data-edge-tool]` 时按控件处理：pointerdown 返回 `ignore`；委托 click 用 `elementFromPoint` 取得按钮并调用 `ctx.link?.clickTool(target)`，返回 true 时不进入空白选中/平移逻辑。拖线、selection、drop 对 `ctx.link`、`ctx.sel` 等后序槽位只在事件发生时读取，不在工厂创建时捕获。
- 预览浮层打开时，在画布其他地方按下先关闭预览（`nest.closePeek()`，`U.13.06` §2），然后照常处理。

### 6.2 选中规则（`U.13.01`）
| 操作 | 结果 |
|---|---|
| 按下节点（不加修饰） | 节点已选中 → 保持选中集合（准备一起拖动）；否则只选它 |
| `Shift` / `Mod` + 按下节点 | 加选 / 减选；减选后不进入拖动 |
| 单击连线 | 只选这条连线；`Shift` 加选 |
| 单击空白（移动 < 3px） | 取消全部选中 |
| 空白拖动（选择工具） | 框选：和节点或便签相交即选中；`Shift` 时与原选中合并（`P.09` K100：按 `U.13.01`，不是 demo v0.5 的"空白拖动 = 平移"） |
- `sel.set` 调用必须提供完整 `{nodeIds, edgeIds, noteIds}`，未选中的种类显式传空数组；本文仅展示nodeIds的简写同样展开后调用，不改 SelectionApi 或 uiStore 签名。
- 写选中：`sel.set` → `ui.actions.select(selectionKey, {scope, nodeIds, edgeIds, noteIds})`；按下节点时立即写（属性页马上切换），框选只在松开时写一次（`W.03.03` §9）。
- `selectionKey = null`（子图库预览这类不能选中的画布，`W.03` §4.2）：不选中，第 5、6、7 行都降为 `pan`（与 `U.13.06-R1` 的预览只读同一规则）。
- 选中节点不打开右栏（`U.09.02-R1`，本文不调 `setRs`）。

### 6.3 拖动节点和便签（`U.13.02` §1）
1. `press` 移动超过 `DRAG_THRESHOLD` → 开始拖动：拖动集合 = 当前选中的节点（去掉 `frozen` 的，`U.10.02` §1）和便签。集合为空 → 不拖动。只读 → 不拖动（`W.06` §6.6）。
2. 只有拖动集合不含便签且含节点时，创建 `gesture = ops.gesture('drag', revert)`；集合含任一便签时不建 gesture，节点与便签都只经 `ctx.live` 做本地预览。开始时保存绑定代次、旧文档/层和本次 groupId（纯节点取 `gesture.groupId`，否则 `deps.newId()`）；`activeGroup()` 在预览和提交待决期间均返回它。所有路径都 `lod.pin(本次节点)`，给节点与便签加 `dragging` 标记。选中/拖动标记统一调用 `ctx.nodes.setMark`，生产组合按节点/便签 model 表分派。
3. 同一帧（`input` 阶段）：`d = (当前 − 起点) / k`；节点和便签共用 `ctx.live` 与 `geom.pos(id)`，每个元素 `p = 原位置 + d`，坐标各自 `geom.snap(v, !alt)`。通过组合后的 `ctx.nodes.moveEl(id)` 更新对应实际 DOM；仅对本次变动节点调用 `edges.updateFor(节点 ids)`。只有无便签的纯节点拖动调用 `gesture.update(move_nodes{moves})`（`W.05` 节流到 250ms）；含便签的混合拖动只保留本地预览，结束时一次 dispatch 完整 Op 数组。
4. 对齐参考线：仅以主节点为准，与可见范围内其他节点比较左边、右边、水平中线、顶边，相差 < 0.5 世界像素时在 `worldUi` 画 1px `--hx-line-3` 线（`U.10.01-R7`）；只显示，不额外吸附。
5. 自动平移：由 pointer 内部唯一控制器持有 `input` 帧循环，`start` 替换当前回调且幂等，不叠加循环，`stop` 清指针与排队工作。每轴按指针距对应边缘的距离 d 计算：`v = clamp((EDGE_PAN_ZONE-d)/EDGE_PAN_ZONE, 0, 1) × EDGE_PAN_MAX`；左/上为正、右/下为负，区外为 0。例：右边缘 6px → `panBy(-9,0)`。pan 后 `onStep(screen,dx,dy)` 用最新 view 重算当前拖动/框选/拖线；指针不动但仍在边缘时继续申请帧，离开边缘、松开、cancel、解绑时停止。框选和拖线复用 `ctx.pointer.autoPan`，不自建循环。
6. 松开：无实际位移时不提交；纯节点手势调用 `gesture.end(最终 move_nodes)`；包含便签的集合将已移动节点的最终 `move_nodes`（若有）和已移动便签的 `update_note{id,to:{pos}}` 放入同一次 `ops.dispatch(ops[], {groupId})`，使用开始时保存的 groupId。即使便签吸附后未动而节点已动，也提交该 move_nodes；整次拖动是一个撤销组。
7. 清理：去掉 `dragging`、参考线、`pin`；`ctx.live` 在 graph store 到达最终位置或提交 Promise 完成时清空；结果为 `rejected` / `dropped` / `blocked` → 立即清空，DOM 回到 store 的位置。
8. 拖动中 `Esc`（`W.06.09` 调 `pointer.cancel()`）：若创建了 gesture 则调用 `gesture.cancel()`；清空 `ctx.live`，节点和便签回到原位，不 dispatch。

- 引擎在拖动期间收到本次手势的 `change`（`groupId` 相同）时不把节点拉回 store 的位置（`W.05` §6.8 第 3 步、`W.06` §6.3）。
- 纯节点拖动服务端记录由 `move_nodes` 合并；含便签拖动可含多条 OpRecord，但同一 groupId 保证整次拖动只有一个撤销组（`C.05-R3`）。无位移则不建提交。
- 便签兼容增量限于 `render/note.ts`/测试：`moveEl` 与普通 sync 都优先读 `ctx.live`，避免结构/内容同步把预览拉回；`setMark` 只切 selected/marquee/dragging 三类，不影响原编辑、颜色、尺寸和 dispose 行为，交互样式放本叶 interact.css。生产组合分发由 .17 完成。
- pointer/select/drag/drop 经 `life.onBind(null)`、`onScope`、`onFull` 取消旧捕获、gesture、框选、autoPan、drop hover 和 pending 预览；异步完成检查绑定代次，只清本次 live，不清新图同 ID。工厂创建时无文档也安全；dispose 解除全部订阅。

### 6.4 框选
- 开始：`press` 在空白处超过阈值；在 `screenUi` 显示框选框（填充 `--hx-marquee`、描边 `--hx-marquee-line`，`U.10.01-R6`），位置和尺寸用 `transform`、`width`、`height` 写（几何值）。
- `marqueeHits` 用 `geom.query(worldRect)` 得到候选 ID，再按 `ctx.model().nodes.has(id)` / `notes.has(id)` 分类为 nodeIds/noteIds；`geom.query` 对当前层的 nodes 与 notes 都做 bounds 相交查询。不改变 Geom 返回类型。
- 每帧命中集合变化时，节点通过组合后的 `ctx.nodes.setMark` 标记；便签也走同一 façade，由 W.06.17 按 model 表分派至 `NoteLayer.setMark`。松开才写一次 selection store。
- 松开：框宽或高 < 3px 当作单击空白；否则 `sel.set`（`additive` 时与原选中取并）；去掉预览标记。
- 拖到边缘时自动平移，框的起点按世界坐标保持。

### 6.5 单击与双击（用 `elementFromPoint` 判断，`W.01-R11`、`U.13.06-R7`）
| 事件 | 指针下的元素 | 结果 |
|---|---|---|
| 单击（按下到松开移动 < 3px） | 容器节点的缩略图 | `nest.peek(id)`（`U.13.06` §1）；拖动过就不预览（`U.13.06` 补充验收 2） |
| 双击 | 容器节点任意位置 | `emit('nav.enter', {containerId})`；只读画布也可以进入（这是导航，不是编辑） |
| 双击 | 非容器节点（不在控件上） | `emit('inspect', {nodeId, focus:'label'})` |
| 双击 | 便签 | `W.06.03` 的便签编辑（只读时不编辑） |
| 双击 | 空白 | `emit('quickAdd.open', {at, world})`（`U.13.02` §3；只读时不发） |
| 单击 | 状态脚按钮、提议条按钮 | 由 `W.06.03` / `W.06.14` 处理（`data-act`） |

### 6.6 右键
`contextmenu`：`preventDefault`；用 `elementFromPoint` 取目标：节点（已在多选里 → `selection`，否则先只选它再给 `node`）、连线、便签、端口、空白；`emit('menu.open', {at: 屏幕坐标, target})`（`U.13.05` §1）。拖动中忽略右键。

### 6.7 从节点库放下（`U.22-R7`、`U.13.02` §3）
- `dragover`：`dataTransfer.types` 含 `PRESET_MIME` → `preventDefault`、`dropEffect='copy'`；每帧最多一次用 `elementFromPoint` 看指针下是不是连线，是 → `edges.setHover(id)` 作插入预览。只读时 `dropEffect='none'`。
- `drop`：解析 JSON（`type` 必须是字符串，`params` 必须是对象，否则忽略并 `console.warn`）；放置点 = 指针世界坐标减去（节点宽 / 2，头部高 / 2），吸附；指针下是连线 → `cmd.addNode(d, {at, insertInto: 连线})`，否则 `cmd.addNode(d, {at})`。
- 节点库条目的半透明拖动预览由 `W.07.02` 用 `setDragImage` 提供。

### 6.8 `cmd.addNode(d, o)`（快速添加、放下、节点库点击共用）
1. 只读 → 返回 `{status:'blocked', reason:'readonly'}`。
2. `at = 'center'`：可见区域（扣掉 `fitInsets`）中心；位置吸附成整数。
3. 新节点 `id = deps.newId()`；`ops` 组成一批：`add_node{scope, node:{id, type, pos, params, label, tags, meta}}`（`meta` 原样带上，只用于显示来源）（容器节点的子图端口由 `W.05` 补，`W.05` §5.2）。
4. `connectFrom`：仅在 `ctx.link?.firstFit` 存在且 `catalog.defs.full` 已含目标 NodeDef 时调用 `firstFit`；找到输入端口就把 `connect` 加入同一批，否则只放节点。Link/NodeDef 尚未就绪时不请求、不缓存后序模块，安全降级为只放节点。
5. `insertInto`：只有原连线、`ctx.link?.firstFit` 和目标 NodeDef 都可用时才尝试插入；两端都兼容才在同一批加入 `disconnect` 与两条 `connect`。模块或 NodeDef 缺失或任一端不兼容时只放节点，不改原线，使用 `canvas.interact.link.addIncompatible` 提示。
6. 一次 `ops.dispatch(批)`（`C.05-R3`）；结果 `applied` / `merged` → `sel.set({nodeIds:[id]})`。

- `cmd.addNote({at})`（`W.07.11` 右键空白处"添加便签"，`P.09` K111）：只读 → `blocked`；`at` 换成世界坐标、吸附；一次 `dispatch(add_note{scope, note:{id: deps.newId(), pos, text: '', size 缺省}})`；成功后选中新便签。

### 6.9 `drag.moveBy(ids, dx, dy, o?)`（给方向键用）
`dispatch(move_nodes{moves}, {groupId: o?.groupId})` 一次（不走手势），`dx`、`dy` 是世界像素（`W.06.09` 传 20 或 100），结果吸附到网格；`frozen` 的节点跳过。`W.06.09` 把连续的方向键传同一个 `groupId`，撤销一次回到原位（`P.09` K104）。

### 6.10 `pointer.last()`
根元素上的 `pointermove`（不论是否在拖动）记录最新屏幕坐标，`pointerleave` 时置 null；`last()` 返回它（`W.06.09` 的 `A` 快速添加、键盘粘贴的落点用，K104）。不额外加监听：与 `W.06.02` §6.8 指针柔光读同一次事件。

## 7. 不变量
- 同一时刻只有一个指针模式；松开、`lostpointercapture`、`Esc` 后回到 `idle`。
- 拖动期间对 store 的写入只有 `gesture.update`（`W.05` 节流）和每帧的 `setView`（自动平移时）；没有 React 提交。
- 拖动结束后 `ctx.live` 为空；节点最终位置都是整数且（未按 `Alt` 时）是 20 的倍数。
- 只读或 `frozen` 的节点从不进入拖动集合。
- 判断单击、双击、右键的目标总是用 `elementFromPoint`，不用 `event.target`。

## 8. 错误处理
| 情况 | 处理 |
|---|---|
| `gesture` / `dispatch` 结果为 `blocked` | 元素回到原位；有失败预检时复用其textKey/vars，否则用 `ctx.blockedTextKey(reason)`，在指针旁显示1.6秒；不能读取不存在的result.textKey |
| 结果为 `rejected`、`dropped`、`proposal` | 节点回到 store 的位置（`W.05` 已回滚或转提议）；提示由 `W.05` 负责 |
| 拖动中连接断开（`ui.net` 不再是 `online`） | 本次拖动照常结束并提交（`W.05` 会排队等重连）；之后的新拖动被只读拦住 |
| 放下的数据不是合法 JSON | 忽略，`console.warn` 一次 |
| 拖动中文档被整图替换（`change.full`） | 取消本次拖动（`gesture.cancel`），按新文档重画 |

## 9. 性能与资源
- 拖 1 个节点每帧脚本 ≤ 1ms，拖 20 个 ≤ 3ms（含相连连线和参考线）；框选每帧 ≤ 2ms（200 节点）。
- `pointermove` 只记录最后一次事件，每帧最多处理一次（`U.17-R3`）。
- 根元素上只有一组指针监听（委托），节点和连线元素上没有监听。

## 10. 验收标准
1. `U.13.01` 表里的每个操作结果正确（单击、`Shift` / `Ctrl` 加减选、框选、`Shift` 框选、单击空白、单击连线）。
2. 拖动 3 秒：服务端只收到 ≤ 13 次 `move_nodes`，操作历史 1 条，`Ctrl+Z` 一次回到原位（`W.05` §10 验收 1）；拖动中按 `Esc` 回到原位且不产生记录。
3. 拖到画布边缘：画布自动平移，节点跟着指针；按住 `Alt` 不吸附网格；与相邻节点左边对齐时出现参考线。
4. 单击子图节点的缩略图弹出预览；拖动后松手不弹出；双击子图节点任意位置进入（`U.13.06` 补充验收 1、2）。
5. 从节点库拖一个 Agent 到画布：在松开处出现并被选中；拖到一条兼容的连线上：节点插在中间，撤销一次恢复原样。
6. 拖动 200 节点图里的 20 个节点：60fps，React 提交 0 次。
7. 断开服务 3 秒后不能拖动节点，可以平移、选中（`U.14.05`）。

### 实施卡
- 要建 / 要改的文件：`web/src/canvas/core/interact/pointer.ts`、`web/src/canvas/core/interact/select.ts`、`web/src/canvas/core/interact/drag.ts`、`web/src/canvas/core/interact/drop.ts`、`web/src/canvas/core/interact/interact.css`、`web/src/canvas/core/types.ts`、`web/src/canvas/core/engine.ts`、`web/src/canvas/core/engine.test.ts`、`web/src/canvas/core/interact/pointer.test.ts`、`web/src/canvas/core/interact/select.test.ts`、`web/src/canvas/core/interact/drag.test.ts`、`web/src/canvas/core/interact/drop.test.ts`、`web/src/canvas/core/render/note.ts`、`web/src/canvas/core/render/note.test.ts`、`web/src/lib/i18n/zh.ts`。
- 不许碰的文件：`web/src/canvas/core/interact/link.ts`、`web/src/canvas/core/interact/edgeTools.ts`、`web/src/canvas/core/interact/keyboard.ts`、`web/src/canvas/core/view/`、`web/src/canvas/core/render/`（逐项白名单中的 note.ts/note.test.ts 兼容增量按 R24 优先）、`web/src/canvas/core/geom/`、`web/src/state/`、`web/src/ops/`、`web/src/panels/`、`web/src/canvas/Canvas.tsx`。
- 函数签名：交互模块按本叶§4。此叶另是共享接缝提供者，只在白名单内的 `types.ts`、`engine.ts` 增补 §4.2–§4.4 的 EngineLife、`EngineCtx.cmd()`/`blockedTextKey(reason)`、具体模块API/工厂返回类型及命令转发；`blockedTextKey` 对 W.05 `PrecheckReason` 穷尽映射，readonly复用 `canvas.interact.readonly`，其他reason使用§4.5 lowerCamel key。ModuleFactories仍为既有18槽且MODULE_ORDER顺序不变。`cmd` 是所有工厂前创建的稳定对象，调用时动态读取已注入模块；工厂不能缓存尚未创建的后序槽。EngineCtx提供者以真实 `engine.test.ts` 用例验证命令转发、blockedTextKey映射、生命周期通知及缺模块空行为；T24也只在 `engine.test.ts`。新增接口能力均按方法级判空；K421原测试与日志断言逐字保留，不改stubModules日志、disposers压栈/逆序或任何既有断言。缺模块时 addNode/addNote/tidy保持旧Promise reject；注入模块后的只读请求可返回blocked。

W.06.07 唯一提供 AutoPanApi 并由 PointerApi 暴露，不增工厂槽。pointer路由按活动模式把同一个自动平移器交给拖动、框选、拖线：`start(onStep)`开启一次，`track(screen|null)`每帧更新位置，`stop()`结束；进入边缘区时按本叶§6.3速度调用`vp.panBy`，再用最新指针位置重算当前手势。边缘阈值/速度只在本叶定义，其他叶不得重写边缘滚动循环。根接缝对wheel和pointerdown调用`life.interrupt()`。
- 测试用例（jsdom；假 `ops`、假 `geom`、假 `raf`；`elementFromPoint` 用测试替身）：
  - `W0607-T1 分类`：按下控件 → `ignore`；中键 → `pan`；空格按住 + 主键 → `pan`；端口圆点 → `port`；节点 → `node`；连线热区 → `edge`；空白 → `blank`
  - `W0607-T2 单选与加选`：单击 a → `[a]`；`Shift` + 单击 b → `[a,b]`；`Mod` + 单击 a → `[b]`；单击空白 → `[]`
  - `W0607-T3 已选中再按下`：选中 a、b 后按下 a 拖动 → a、b 一起动
  - `W0607-T4 阈值`：移动 2px 松开 → 单击，不建手势；移动 4px → 拖动
  - `W0607-T5 吸附`：拖动位移 (33, 47) → 位置 (+40, +40)；按住 `Alt` → (+33, +47)，且仍为整数
  - `W0607-T6 手势与便签组合`：纯节点拖 3 秒时 `gesture.update` 每帧调用、`end` 1 次；节点加便签混合拖动时二者按同一指针预览，松开只调用一次 `dispatch`，批内含 `move_nodes` 与全部 `update_note`，共享同一新 `groupId`，undo 一次全部回原位。

  - `W0607-T7 Esc 取消`：拖动中 `pointer.cancel()` → 纯节点gesture.cancel 1次；混合不建gesture且不dispatch；两种路径ctx.live清空、元素回到原transform；解绑/scope/full同样取消且旧Promise不能清新图同ID的live
  - `W0607-T8 frozen 与只读`：选中集合含 `frozen` 节点 → 它不动；`readonly` → 不进入拖动
  - `W0607-T9 回声不拉回`：拖动中收到 `change{groupId: 本手势}` → 被拖节点的 `transform` 不变
  - `W0607-T10 框选`：从 (0,0) 拖到 (300,200) → 相交的 3 个节点和 1 个便签有预览标记；松开 `ui.actions.select` 调用 1 次；`Shift` 框选与原选中合并
  - `W0607-T11 参考线`：两个节点左边相同 x → 1 条竖线；相差 1px → 0 条
  - `W0607-T12 自动平移`：指针停在距右边缘 6px → 每帧 `vp.panBy(-9, 0)`（(24−6)/24×12）
  - `W0607-T13 缩略图`：按下缩略图不移动松开 → `nest.peek`；移动 10px 松开 → 不预览
  - `W0607-T14 双击`：容器节点 → `nav.enter`；普通节点 → `inspect{focus:'label'}`；空白 → `quickAdd.open`；只读时空白双击不发
  - `W0607-T15 指针捕获后取目标`：捕获后 `click.target` 为根元素，`elementFromPoint` 返回缩略图 → 仍判定为点了缩略图（`W.01-R11` 的回归用例）
  - `W0607-T16 右键`：右键多选中的一个 → `menu.open{target:{kind:'selection'}}`；右键未选中的节点 → 先只选它，`target.kind='node'`
  - `W0607-T17 放下`：注入独立假link.firstFit及目标NodeDef，`drop` 带 `{type:'Agent'}` → 一次 `dispatch`，含 `add_node`（ID 来自 `deps.newId`、位置吸附）；放在兼容连线上 → `add_node`、`disconnect`、两条 `connect` 在同一批
  - `W0607-T18 addNode connectFrom`：注入独立假link.firstFit及目标NodeDef，从 `result` 端口快速添加 → 批里有 `connect` 到新节点第一个兼容输入
  - `W0607-T19 不能选中的画布`：`selectionKey=null` → 空白和节点上拖动都是平移，不调 `select`
  - `W0607-T21 引擎共享接缝与K421兼容`：命令分别转到对应已注入模块；缺模块时 addNode/addNote/tidy 保持既有 reject 行为、exec=false、mountSlot 返回空解除函数、void 命令不动作；对只读已注入模块断言 blocked；life按unbind/bind、scope、full、interrupt次序通知且退订幂等；K421原用例和正逆序日志断言逐字不变。
  - `W0607-T22 便签渲染接缝`：`createNoteLayer.moveEl(id)` 读取 `ctx.live` 并更新便签 transform；sync不会覆盖live位置；`setMark` 切换 `is-selected`、`is-marquee`、`is-dragging`；`geom.query` 命中便签 ID 后 `marqueeHits` 归入 noteIds。
  - `W0607-T23 后序连线模块缺失`：生产顺序 link 工厂尚未注入时调用 `cmd.addNode(connectFrom)` 只提交 `add_node`；`insertInto` 只放节点、不改原线并调用 `deps.t('canvas.interact.link.addIncompatible')`；NodeDef 未加载同样安全降级。link 工厂可用后 firstFit 正常连线。
  - `W0607-T24 交互文案键`：本叶及其余交互叶共用的 W.06 §4.5 全部keys（interact、peek、run、group及common.undo）在zh.ts存在；在 `web/src/canvas/core/engine.test.ts` 对每个PrecheckReason断言 `blockedTextKey` 映射及目标key存在，保持W10-T13格式规则。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - `W0607-T20 端到端`：由第⑫片 W.12 在生产应用、真实浏览器设施就绪后执行本叶§10验收1–5、7；spec为`web/tests/e2e/canvas-select-drag.spec.ts`。

- 允许使用的依赖：无运行时依赖；本叶单元测试用 `vitest`、`jsdom`。浏览器 spec 与真实浏览器执行在 W.12 第⑫片，生产组合单测在 W.06.17；二者不属于本叶依赖。
- 禁止事项：`G.02.05` 全部（特别是 R6、R25）；另：拖动进行中不调 `dispatch`（纯节点只用gesture.update，含便签仅松手一次dispatch）；不给节点、连线元素单独绑定监听；不用 `event.target` 判断单击、双击、右键的目标；拖动中不写 ui store；不在框选过程中写选中。
- 完成标志：`G.14` 全部条件；本叶单元测试 `W0607-T1`–`T19`、`T21`–`T24` 通过。生产浏览器验收由第⑫片 W.12 执行 `W0607-T20`。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | K467：blocked原因由共享 `EngineCtx.blockedTextKey` 穷尽映射；键名按W10-T13转lowerCamel，W0607-T24归engine.test.ts | 既有W10-T13拒绝下划线键；保留W.10及其测试不变，后叶不得自拼reason键 |
| 2026-12-09 | K466：共享接口/life/文案由.07提供，精确白名单、单元与跨叶编号收口；生产组合由.17，浏览器归W.12第⑫片、性能归W.11 | ⑪c开工复查；不以单元通过代替浏览器或性能验收 |
| 2026-11-23 | `drag.moveBy` 增加 `groupId`；新增 §6.10 `pointer.last()`；`selectionKey = null` 的例子改为子图库预览 | 第 7 棒；`P.09` K103、K104 |
| 2026-11-23 | `PRESET_MIME` 的 JSON 与 `add_node` 带 `meta`；`createDrop` 同时实现 `cmd.addNote`（屏幕坐标换世界坐标、吸附后一次 `add_note`，便签缺省尺寸 `L.noteW` × `L.noteH`） | 第 8 棒写 `W.07`；`P.09` K111、K114 |
