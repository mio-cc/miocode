# W.06 画布引擎

| 项 | 内容 |
|---|---|
| 编号 | W.06 |
| 类型 | 实施 |
| 上级 | W 前端实现 web/ |
| 下级 | W.06.01 引擎生命周期、W.06.02 视图变换、W.06.03 节点渲染、W.06.04 连线渲染、W.06.05 LOD 与视口裁剪、W.06.06 DOM 池、W.06.07 选择与拖动、W.06.08 连线交互、W.06.09 键盘交互、W.06.10 几何计算、W.06.11 自动布局、W.06.12 小地图、W.06.13 嵌套子图、W.06.14 幽灵节点与提议渲染、W.06.15 运行状态渲染、W.06.16 画布生产装配、W.06.17 生产交互装配、W.06.18 画布片质量收口、W.06.19 换层引用归属修复 |
| 状态 | 已审 |
| 素材 | 设07、设08、设09、设17（§1–§6、§9）；demo `设计规范_v0.3/src/23_geom.js`、`24_render.js`；demo v0.5（v0.5.11）`25_pointer.js`、`29_nest.js`、`37_nodes.js`、`40_tidy.js`、`14_nodes.css`、`15_art.css`；`P.09` K94–K101、K102–K110、K469 |
| 最后修改 | 2026-12-11 |

## 1. 职责
`web/src/canvas/`：显示和编辑图的命令式引擎 `CanvasEngine`。它把 graph / view / run / model store 的内容画成 DOM（世界容器、节点、便签、连线、叠加层），处理画布上的指针、滚轮、键盘和拖放，把用户的修改交给 `OpsApi`（`W.05`），把需要 React 处理的请求（菜单、快速添加、属性页、进入子图的路由）发到引擎事件上。平移、缩放、拖动、运行状态更新期间 React 提交为 0（`U.17-R10`）。

本文把 18 个叶子的分工、目录、共用类型、模块之间的接口、帧阶段、绑定/换层/整图替换和销毁接缝一次定下来；叶子只细化本文，不另起接口。W.06.16 单独负责基础渲染模块装配；W.06.07 先交付交互共用类型、命令转发与生命周期接缝；W.06.17 最后负责交互工厂的生产注入与真实组合回归。W.06.18 是片内静态质量收口，不新增引擎模块。

## 2. 不做什么
| 不做 | 归谁 |
|---|---|
| 图数据的存放、规范化、选择器 | `W.03.01`（引擎只读 `GraphModel` 和 `change`） |
| 预检、乐观应用、提交、回滚、撤销、端口兼容判断、类型推断 | `W.05`（引擎只调 `OpsApi`） |
| 当前层的来源（URL）、改 URL | `W.02.01`（引擎发 `nav.enter` / `nav.leave`，由 `Canvas.tsx` 调 `useNav()`） |
| 视图的持久化、按层记忆 | `W.03.02`（引擎读写 view store） |
| 选中的存放 | `W.03.03`（引擎调 `ui.actions.select`） |
| 菜单、快速添加面板、命令面板、属性页、下拉浮层、提示框的界面 | `W.07.11`、`W.07.03`、`W.08.04`（引擎只发事件、给锚点） |
| 停靠栏、小地图、父图位置卡的外框、按钮和拖动 | `W.07.06`（引擎只往它提供的挂载点里画缩略图） |
| 快捷键的注册中心和分发顺序 | `W.02.04`（引擎通过 `CanvasKeys` 注册处理函数） |
| 节点库的列表和拖出 | `W.07.02`（拖到画布上的放下由 `W.06.07` 处理） |
| 运行事件的接收与投影 | `W.03.04`（引擎订阅 `live`） |
| 提议数据、档位 | `W.03.06` |
| 列表视图（`U.16` §4） | `W.07.03` |
| 设计令牌取值 | `U.02`、`U.03`、`U.05`、`U.06` |

## 3. 继承的上级约束
`W-R1`–`R4`、`R8`、`R9`、`R11`、`R14`；`W.01-R5`、`R6`、`R9`–`R11`、`R14`、`R16`；`W.01` §3.3；`W.03` §4.2、§6.3、§6.5；`G.06.02-R1`–`R6`；`G.06.03-R1`、`R6`–`R9`；`G.04.02`；`G.04.06`；`G.02.05-R23`–`R26`；`U.10` 全部；`U.17` 全部；`U.07.01`–`U.07.04`；`U.13.01`–`U.13.06`；`U.16` §3；`U.05`；`U.06` §3；`U.08-R3`；`U.12` §2–§5；`U.14.05`；`U.22-R7`；`U.23-R3`、`R7`–`R9`；INV-08、INV-20、INV-24；`P.09` K75、K76、K90、K94–K110。

## 4. 接口

### 4.1 目录与分工
```
web/src/canvas/
├─ Canvas.tsx            W.06.16 基础生产装配；W.06.17 交互生产装配（追加注入）
├─ CanvasOverlays.tsx    W.06.01 React 浮层
├─ adapters.ts           W.06.01 keys / theme / i18n 适配
├─ Canvas.assembly.test.tsx   W.06.16 基础组合回归
├─ Canvas.interact.assembly.test.tsx   W.06.17 完整交互组合回归
└─ core/                 不 import React（W-R1）
   ├─ engine.ts  types.ts  frame.ts  emitter.ts  scene.ts     W.06.01；W.06.07仅扩充共享接口/路由接缝
   ├─ view/      viewport.ts wheel.ts fit.ts animate.ts background.ts resize.ts   W.06.02
   ├─ render/    node.ts widgets.ts note.ts                  W.06.03
   │             edge.ts                                     W.06.04
   │             lod.ts cull.ts                              W.06.05
   │             pool.ts                                     W.06.06
   ├─ interact/  pointer.ts select.ts drag.ts drop.ts interact.css   W.06.07
   │             link.ts edgeTools.ts link.css                W.06.08
   │             keyboard.ts focus.ts clipboard.ts keyboard.css W.06.09
   ├─ geom/      const.ts shape.ts ports.ts bezier.ts hit.ts index.ts   W.06.10
   ├─ layout/                                                W.06.11
   ├─ minimap/   paint.ts minimap.ts minimap.css             W.06.12（paint.ts 是所有简化图的绘制器）
   ├─ nest/      index.ts peek.ts transition.ts locate.ts card.ts nest.css W.06.13
   ├─ ghost/                                                 W.06.14
   └─ runBridge.ts                                           W.06.15
```
- ⑪c顺序：`.07 → .08 → .11 → .12 → .13 → .09 → .15 → .18 → .17`；`.18` 只收口已交付模块的静态格式/样式门禁，不属于生产工厂或浏览器验收。W.06.07 在 W.06.16 之后先提供交互共用类型、命令/life 与便签兼容；其余后序模块只用共享接口。W.06.17 在质量修复后最后向 Canvas.tsx 注入已交付工厂并做真实模块组合回归。Playwright/e2e/visual 仍归 W.12 第⑫片，性能仍归 W.11；不把组合单测记成浏览器或性能通过。


### 4.2 对外：给 `Canvas.tsx` 和面板
```ts
// web/src/canvas/core/types.ts（实现归 W.06.01）
import type { Category, NodeDef, PortRef, TypeRef, Ulid, NodeState } from '@/lib/protocol';
import type { CanvasStores, Scope } from '@/state/types';
import type { View } from '@/state/viewStore';
import type { UiStoreApi } from '@/state/uiStore';
import type { CatalogStoreApi } from '@/state/catalogStore';
import type { OpsApi, DispatchResult, PrecheckReason } from '@/ops/types';

export type Pt = { x: number; y: number };                 // 世界坐标或屏幕坐标（相对画布根元素左上角），变量名写明：world / screen
export type Rect = { x: number; y: number; w: number; h: number };
export type Lod = 1 | 2 | 3;
export type CanvasKind = 'main' | 'replay' | 'library';   // 主画布、回放页、子图库预览（预览浮层不是画布实例，是主画布 nest/ 里的 canvas 简化图，K103）

export type CanvasShortcutId =                              // W.02.04 §4.1 里 layer 为 canvas / nest 的条目
  | 'tool.select' | 'tool.pan' | 'tool.pan.hold' | 'node.quickAdd' | 'sel.delete' | 'sel.all' | 'sel.duplicate'
  | 'clip.copy' | 'clip.paste' | 'group' | 'ungroup' | 'undo' | 'redo' | 'view.fit' | 'view.focusSel' | 'layout.tidy'
  | 'node.rename' | 'sel.move' | 'sel.moveFar' | 'focus.nextNode' | 'focus.prevNode' | 'link.keyboard' | 'menu.context'
  | 'nest.peek' | 'nest.enter' | 'nest.up' | 'canvas.escape';
export type CanvasKeys = {                                  // Canvas.tsx 把 W.02.04 的 keys.on 适配进来（W.02.04 §4.2）
  on(id: CanvasShortcutId, h: (e: KeyboardEvent, phase: 'down' | 'up') => boolean, o?: { when?: () => boolean }): () => void;
  label(id: CanvasShortcutId): string;
  overlay(kind: 'peek', h: (e: KeyboardEvent) => boolean): () => void;   // W.02.04 的 pushOverlay('peek')：预览浮层打开期间的 Esc / Enter（K104）
};
export type ThemeHooks = {                                  // W.02.03 themeController 的适配
  reducedMotion(): boolean;
  subscribe(fn: (changed: readonly ('palette' | 'theme' | 'motion')[]) => void): () => void;
};
export type EngineDeps = {
  kind: CanvasKind;
  ui: UiStoreApi;                  // 选中、工具、连接状态、fitInsets、提示（W.03.03）
  catalog: CatalogStoreApi;        // NodeDef、数据类型（W.03 §4.5）
  keys: CanvasKeys | null;         // 只有主画布注册快捷键
  theme: ThemeHooks;
  t: (key: string, vars?: Record<string, string | number>) => string;   // W.10 的 t.dyn；自己写的键用 canvas. 或 common.，OpsApi 给的 textKey 原样传入（K159）
  newId: () => Ulid;               // W.04.01 的 newUlid：新建节点、便签、连线的 ID
  icon: (name: string) => SVGSVGElement;   // U.08 图标表里的图标（Canvas.tsx 从 W.08 的图标模块取，每次返回新元素）
  now?: () => number;              // 测试注入
  raf?: (cb: FrameRequestCallback) => number;
  caf?: (h: number) => void;
};
export type BoundDoc = { stores: CanvasStores; ops: OpsApi | null };   // ops = opsFor(stores.graph)（W.05 §4.2）
export type EngineLife = {
  onBind(fn: (doc: BoundDoc | null) => void): () => void;
  onScope(fn: (from: Scope, to: Scope) => void): () => void;
  onFull(fn: () => void): () => void;
  onInterrupt(fn: () => void): () => void;
  interrupt(): void;
};

export type HitTarget =
  | { kind: 'canvas' } | { kind: 'node'; id: Ulid } | { kind: 'selection'; nodeIds: readonly Ulid[] }
  | { kind: 'edge'; id: Ulid } | { kind: 'note'; id: Ulid } | { kind: 'port'; ref: PortRef; dir: 'in' | 'out' };
export type EngineEvents = {                                // 引擎事件（P.06 §10），W.01-R10
  ready: { scope: Scope };
  'nav.enter': { containerId: Ulid };                      // → useNav().enterLayer（W.02.01）
  'nav.leave': { to: Scope };                              // → useNav().leaveTo
  'menu.open': { at: Pt; target: HitTarget };              // 右键、Shift+F10 → W.07.11（at 为屏幕坐标）
  'quickAdd.open': { at: Pt; world: Pt; from?: { port: PortRef; type: TypeRef }; insert?: Ulid };   // 双击空白、A、拖线到空白、连线中点"+"
  'inspect': { nodeId: Ulid; focus: 'first' | 'label' | { param: string } };   // Enter（非容器）、双击非容器节点、F2 → 属性页
  'param.editLarge': { nodeId: Ulid; key: string };        // 双击节点上的多行文本（U.10.07-R1）
  'prompt.preview': { nodeId: Ulid };                      // 指令框的眼睛按钮（U.10.07 §3）
  'popover.select': { anchor: Rect; nodeId: Ulid; key: string; value: string;
                      options: readonly { value: string; label: string; disabled?: boolean }[] | 'connection' | 'model' | 'rolecard';
                      pick(v: string): void; close(): void };   // 节点内联下拉 → CanvasOverlays
  'hovercard.open': { anchor: Rect; kind: 'ai'; nodeId: Ulid };   // AI 角标悬停卡（U.12 §2）
  'hovercard.close': {};
  'tree.locate': { scope: Scope };                         // 预览浮层的"在结构树中定位" → W.07.02（K104）
  'node.action': { nodeId: Ulid; act: 'approve' | 'deny' | 'rerun' | 'details' };   // 节点上的按钮 → Canvas.tsx 转给 session / run 的 action（rerun = 从这里重跑，U.19.05）
};
export type EngineCommands = {                              // 引擎命令（P.06 §10）：面板、快捷键、路由调用
  fit(o?: { animate?: boolean }): Promise<View>;                                  // W.06.02
  focusNodes(ids: readonly Ulid[], o?: { animate?: boolean }): Promise<View>;     // W.06.02
  zoomBy(f: number): void;                                                        // 停靠栏 + / −，以视口中心
  addNode(d: { type: string; params?: Record<string, unknown>; label?: string; tags?: readonly string[]; meta?: Record<string, unknown> },
          o: { at: Pt | 'center'; connectFrom?: PortRef; insertInto?: Ulid }): Promise<DispatchResult>;   // W.06.07；快速添加、节点库点击添加；meta.preset 只用于显示来源（C.15-R1，K114）
  addNote(o: { at: Pt }): Promise<DispatchResult>;                                // W.06.07：右键空白处"添加便签"（at 为屏幕坐标；没有对应快捷键，不能经 exec，K111）
  tidy(ids?: readonly Ulid[]): Promise<DispatchResult>;                           // W.06.11
  locate(t: { scope: Scope; nodes: readonly Ulid[] }): void;                      // W.06.13：撤销后定位、监控页步骤、"看这里"
  highlight(ids: readonly Ulid[], kind: 'look' | 'model'): void;                  // W.06.13；U.10.05 §2
  peek(nodeId: Ulid): void;  closePeek(): void;                                   // W.06.13
  mountSlot(kind: 'minimap' | 'nestCard', host: HTMLElement): () => void;         // W.06.12、W.06.13：React 外框提供挂载点；只路由到已注入的 minimap/nest 模块，未注入时返回空解除函数，不在 host 创建临时子元素
  exec(id: CanvasShortcutId, o?: { at?: Pt; target?: HitTarget }): Promise<boolean>;   // W.06.09：停靠栏、右键菜单、命令面板执行与快捷键相同的动作（K104）
};
```
```ts
// web/src/canvas/core/engine.ts（W.06.01）
export class CanvasEngine {
  constructor(root: HTMLDivElement, deps: EngineDeps, modules?: Partial<ModuleFactories>);
  readonly events: { on<K extends keyof EngineEvents>(k: K, fn: (p: EngineEvents[K]) => void): () => void };
  readonly cmd: EngineCommands;
  bind(doc: BoundDoc | null): void;     // 切换会话、换图；null = 空白画布（U.14.02）
  dropDoc(graphId: Ulid): void;         // 工作区释放时丢掉这份文档的 DOM 缓存（W.03.05 onDispose）
  boundDoc(): BoundDoc | null;         // 已有公共只读入口，CanvasOverlays 取 origin/history/ops（K434）
  destroy(): void;                      // 幂等
}
```
- `mountSlot` 是 `W.01-R10`"不互相持有 DOM 引用"的唯一例外：React 外框把一个空容器交给引擎，引擎在里面建、管、删自己的 `<canvas>`，返回的函数解除挂载；双方都不碰对方的其他元素（`P.09` K98）。
- `cmd` 是 EngineCtx 上的延迟命令门面 `ctx.cmd()`，由 W.06.07 在 `engine.ts` 建立转发：`addNode/addNote→drop`、`tidy→layout`、`exec→keyboard`、`mountSlot→minimap/nest.mountCard`、`highlight→nest.highlight`。模块未注入时兼容现有行为：addNode/addNote/tidy仍拒绝 `canvas.unavailable/readonly`，exec=false，挂载返回空解除函数，void命令不动作，highlight回退到nodes.flash。
- EngineLife 在 W.06.07 的引擎接线中提供 onBind/onScope/onFull/onInterrupt 订阅和 interrupt() 通知。bind 先通知旧文档解绑，再通知新 ready 文档绑定；未 ready 时RunBridge保持null。scope/full变更先取消手势或动画再同步；pointerdown、wheel 和有效画布快捷键发出 interrupt 供布局动画完成。监听返回取消函数，destroy 时先解绑文档，再逆序dispose并释放监听。K421 原组装和逆序销毁断言逐字保留。


### 4.3 内部：每个模块拿到的上下文
```ts
// web/src/canvas/core/types.ts（续）
export type FramePhase = 'input' | 'view' | 'struct' | 'patch' | 'run' | 'geom' | 'cull' | 'overlay';
export type Frame = { request(phase: FramePhase, task: () => void): void };   // 同一帧同一 task 只执行一次（W.06.01）
export type SceneChange = { full: boolean; nodes: ReadonlySet<Ulid>; edges: ReadonlySet<Ulid>; notes: ReadonlySet<Ulid>; structure: boolean };
export type Scene = {                                       // W.06.01 建好的 DOM 骨架
  root: HTMLDivElement;  bg: HTMLDivElement;  world: HTMLDivElement;   // bg：网格与背景（W.06.02），不是 world 的祖先
  edgeSvg: SVGSVGElement;  edgeBase: SVGGElement;  edgeFlow: SVGGElement;  edgeGhost: SVGGElement;  edgePreview: SVGPathElement;
  notes: HTMLDivElement;  nodes: HTMLDivElement;  ghosts: HTMLDivElement;
  worldUi: HTMLDivElement;    // 世界坐标的叠加物：对齐参考线、吸附光环、连线中点按钮、AI 光标
  screenUi: HTMLDivElement;   // 屏幕坐标的叠加物：框选框、拖线原因提示、端口提示
};
export type EngineCtx = {
  readonly deps: EngineDeps;  readonly scene: Scene;  readonly frame: Frame;
  readonly emit: <K extends keyof EngineEvents>(k: K, p: EngineEvents[K]) => void;
  cmd(): EngineCommands; readonly life: EngineLife; blockedTextKey(reason: PrecheckReason): string; // cmd getter 延迟读取；K421模块创建时也可安全调用；blocked reason共用映射由W.06.07提供
  doc(): BoundDoc | null;  model(): GraphModel | null;  scope(): Scope;
  view(): View;  viewport(): { w: number; h: number }; toWorld(s: Pt): Pt; toScreen(w: Pt): Pt;
  readonly(): boolean;
  live: Map<Ulid, Pt>;
  // K421：未注入的模块为空，调用方先判空，按空操作处理
  vp?: ViewportApi; geom?: Geom; pool?: Pool; lod?: LodApi; nodes?: NodeLayer; edges?: EdgeLayer;
  pointer?: PointerApi; sel?: SelectionCtl; drag?: DragCtl; drop?: DropApi; link?: LinkCtl;
  thumbs?: ThumbPainter; minimap?: MinimapApi; nest?: NestModuleApi; ghost?: GhostApi;
  runBridge?: RunBridgeApi; layout?: LayoutApi; keyboard?: KeyboardApi;
};
```


### 4.4 模块之间的接口（叶子必须按这个形状实现）
```ts
// W.06.02 view/viewport.ts
export type ViewportApi = { apply(v: View): void; panBy(dxScreen: number, dyScreen: number): void; zoomAt(s: Pt, f: number): void;
  animateTo(v: View): Promise<View>; reveal(r: Rect): Promise<View>; zooming(): boolean; onSettle(fn: (k: number) => void): () => void };
// W.06.10 geom/index.ts
export const L: Readonly<{ nodeW: number; nodeWSm: number; head: number; pad: number; row: number; widget: number;
  widgetArea: number; groove: number; thumb: number; foot: number; grid: number; port: number; portHit: number; snapR: number; edgeHit: number;
  noteW: number; noteH: number }>;   // 便签缺省尺寸（C.02.05 Note.size 缺省时）
export type PortSlot = { name: string; dir: 'in' | 'out'; index: number; label: string; type: TypeRef; cat: Category;
  required: boolean; multi: boolean; dynamic: boolean; promoted: boolean; variable: boolean };   // variable：提示词 {{变量}} 端口
export type WidgetSlot = { key: string; widget: string; tall: boolean; boundFrom: Ulid | null; locked: boolean };
export type NodeShape = { w: number; h: number; inPorts: readonly PortSlot[]; outPorts: readonly PortSlot[];
  widgets: readonly WidgetSlot[]; thumb: boolean; foot: boolean; collapsed: boolean; known: boolean; sig: string };   // sig 变了 = 节点内部要重建
export type PortCand = { ref: PortRef; at: Pt };
export type Geom = {
  shape(id: Ulid): NodeShape;  setFoot(id: Ulid, on: boolean): void;
  pos(id: Ulid): Pt;  box(id: Ulid): Rect;  portPos(ref: PortRef, dir: 'in' | 'out'): Pt;
  edgePath(edgeId: Ulid): { d: string; mid: Pt } | null;  bezier(a: Pt, b: Pt): { d: string; mid: Pt };
  bounds(ids?: Iterable<Ulid>): Rect | null;  query(r: Rect): readonly Ulid[];
  nearestPort(c: readonly PortCand[], p: Pt, r: number): PortCand | null;  snap(v: number, on: boolean): number;
  forModel(m: GraphModel): Pick<Geom, 'shape' | 'pos' | 'box' | 'portPos'>;   // 按另一份模型（幽灵预览图）计算，不读 live（K104）
};
// W.06.06 render/pool.ts
export type Pool = { node(id: Ulid): HTMLDivElement; note(id: Ulid): HTMLDivElement; edge(id: Ulid): SVGGElement;
  has(kind: 'node' | 'note' | 'edge', id: Ulid): boolean; release(kind: 'node' | 'note' | 'edge', id: Ulid): void;
  switchScope(from: Scope, to: Scope): void; switchDoc(graphId: Ulid | null): void; dropDoc(graphId: Ulid): void };
// W.06.05 render/lod.ts
export type LodApi = { level(): Lod; onChange(fn: (l: Lod) => void): () => void; visible(id: Ulid): boolean; culling(): boolean;
  onReveal(fn: (nodeIds: readonly Ulid[]) => void): () => void; pin(ids: Iterable<Ulid>): () => void };   // pin：拖动、键盘焦点中的节点不被裁剪
// W.06.03 render/node.ts
export type NodeRunLook = { state: NodeState; last: boolean; pct?: number; text?: string; meta?: string;
  round?: { cur: number; max: number }; approvalId?: Ulid; retry?: boolean };   // last：U.10.02-R2 "上次"
export type NodeMark = 'selected' | 'marquee' | 'dragging' | 'ghost' | 'ghost-remove' | 'dim' | 'ref-newer';
export type NodeLayer = { sync(c: SceneChange): void; moveEl(id: Ulid): void; setRun(id: Ulid, r: NodeRunLook | null): void;
  setMark(id: Ulid, m: NodeMark, on: boolean): void; flash(id: Ulid, kind: 'focus' | 'model', times?: 1 | 2): void;
  repaintThumb(id: Ulid): void; renderInto(el: HTMLDivElement, rec: NodeRec, o: { ghost: true }): void; el(id: Ulid): HTMLDivElement | undefined };
// W.06.07 对既有 render/note.ts 的兼容增量：不新增工厂槽，W.06.17 局部组合到 nodes
export type NoteLayer = {
  sync(c: SceneChange): void;
  moveEl(id: Ulid): void;
  setMark(id: Ulid, mark: 'selected' | 'marquee' | 'dragging', on: boolean): void;
  edit(id: Ulid): void;
};
// 生产 nodes 槽的 moveEl/setMark 对节点与便签按 model 表分发；其余 NodeLayer 方法仍仅针对节点。
// W.06.04 render/edge.ts
export type EdgeLayer = { sync(c: SceneChange): void; updateFor(nodeIds: Iterable<Ulid>): void; ofNode(id: Ulid): readonly Ulid[];
  paintSelection(ids: ReadonlySet<Ulid>): void; setHover(id: Ulid | null): void; setRun(id: Ulid, look: 'idle' | 'done' | 'inactive'): void;
  setFlow(id: Ulid, on: boolean): void; setMark(id: Ulid, m: 'ghost' | 'ghost-remove', on: boolean): void;
  preview(a: Pt | null, b?: Pt, look?: 'free' | 'snap' | 'bad', cat?: Category): void };
// W.06.07 interact/pointer.ts、select.ts、drag.ts：共享边缘自动平移，不新增工厂槽位
export type AutoPanApi = {
  start(onStep: (screen: Pt, dxScreen: number, dyScreen: number) => void): void;
  track(screen: Pt | null): void;
  stop(): void;
};
export type PointerMode = 'idle' | 'pan' | 'drag' | 'marquee' | 'link' | 'control';
export type PointerApi = {
  mode(): PointerMode;
  cancel(): boolean;
  setTempPan(on: boolean): void;
  last(): Pt | null;
  autoPan: AutoPanApi;
};
export type SelectionApi = {
  current(): CanvasSelection;
  set(s: Omit<CanvasSelection, 'scope'>): void;
  has(kind: 'node' | 'edge' | 'note', id: Ulid): boolean;
};
export type DragApi = {
  activeGroup(): Ulid | null;
  moveBy(ids: readonly Ulid[], dx: number, dy: number, o?: { groupId?: Ulid }): Promise<DispatchResult>;
};
export type SelectionCtl = SelectionApi & {
  marquee: { start(screen: Pt, additive: boolean): void; move(screen: Pt): void; end(): void; cancel(): void };
};
export type DragCtl = DragApi & {
  begin(ids: { nodes: readonly Ulid[]; notes: readonly Ulid[] }, screen: Pt): void;
  move(screen: Pt, alt: boolean): void;
  end(): Promise<void>;
  cancel(): boolean;
};
export type DropApi = { addNode: EngineCommands['addNode']; addNote: EngineCommands['addNote'] };
// W.06.08 interact/link.ts（W.06.09 键盘连线也用它）
export type LinkApi = {
  targets(from: PortRef): readonly { ref: PortRef; check: Precheck }[];
  connect(from: PortRef, to: PortRef, o?: { replacing?: Ulid }): Promise<DispatchResult>;
  disconnectPort(ref: PortRef, dir: 'in' | 'out'): Promise<DispatchResult>;
  firstFit(type: TypeRef, def: NodeDef, dir: 'in' | 'out'): string | null;
};
export type LinkCtl = LinkApi & {
  begin(ref: PortRef, dir: 'in' | 'out', screen: Pt, alt: boolean): boolean;
  move(screen: Pt): void;
  end(screen: Pt): Promise<void>;
  cancel(): void;
  hover(target: Element | null, screen: Pt): void;
  clickTool(target: Element): boolean; // elementFromPoint命中[data-edge-tool]后处理插入/删除并返回true，屏蔽空白框选/平移
};
export type LayoutApi = { tidy: EngineCommands['tidy']; busy(): boolean; finish(): void };
export type KeyboardApi = { exec: EngineCommands['exec'] };
export type MinimapApi = { mount(host: HTMLElement): () => void };
export type NestApi = {
  peek(nodeId: Ulid): void;
  closePeek(): boolean;
  peekOpen(): boolean;
  beforeSwitch(from: Scope, to: Scope): void;
  afterSwitch(from: Scope, to: Scope): void;
  docSwitched(): void;
  locate(t: { scope: Scope; nodes: readonly Ulid[] }): void;
};
export type NestModuleApi = NestApi & {
  highlight: EngineCommands['highlight'];
  mountCard(host: HTMLElement): () => void;
};
export type GhostApi = { sync(): void };
export type RunBridgeApi = { bind(doc: BoundDoc | null): void; resync(): void };
// W.06.12 minimap/paint.ts
export type ThumbPainter = {
  paint(cv: HTMLCanvasElement, src: { model: GraphModel; scope: Scope; live?: LiveRun | null },
    o: { mode: 'thumb' | 'mini' | 'card' | 'peek'; mark?: Ulid; view?: View }): { s: number; ox: number; oy: number };
};

export type Disposable = { dispose?(): void };
export type ModuleFactory<T> = (ctx: EngineCtx) => T & Disposable;
export type ModuleFactories = {
  geom: ModuleFactory<Geom>; pool: ModuleFactory<Pool>; vp: ModuleFactory<ViewportApi>; lod: ModuleFactory<LodApi>;
  nodes: ModuleFactory<NodeLayer>; edges: ModuleFactory<EdgeLayer>; sel: ModuleFactory<SelectionCtl>; drag: ModuleFactory<DragCtl>;
  drop: ModuleFactory<DropApi>; link: ModuleFactory<LinkCtl>; thumbs: ModuleFactory<ThumbPainter>;
  minimap: ModuleFactory<MinimapApi>; nest: ModuleFactory<NestModuleApi>; ghost: ModuleFactory<GhostApi>;
  runBridge: ModuleFactory<RunBridgeApi>; layout: ModuleFactory<LayoutApi>; keyboard: ModuleFactory<KeyboardApi>;
  pointer: ModuleFactory<PointerApi>;
};
// MODULE_ORDER 保持既有18槽位与先后顺序；AutoPan由pointer内部持有，不增槽。
```
- `GraphModel`、`NodeRec`、`CanvasSelection`、`LiveRun`、`Precheck` 分别来自 `W.03.01`、`W.03.03`、`W.03.04`、`W.05` 的导出类型（`W.01-R6`）。
- `NodeShape` 的端口类型：声明里是 `$T` 的端口取 `OpsApi.portTypes(scope)` 的推断结果（`W.05` §4.1，`P.09` K99），推断不到为声明值；显示类别按 `C.04.01-R4`。`firstFit` 用 `OpsApi.fits(src, dst)`（同样是 K99 新增）判断两个数据类型能不能接。
- 模块用工厂创建：`createXxx(ctx): Xxx & { dispose(): void }`，由 `engine.ts` 按 §6.1 的既有 `MODULE_ORDER` 组装；W.06.07、W.06.08、W.06.09、W.06.11、W.06.12、W.06.13、W.06.15 的具体返回接口按 EngineCtx 槽位表。`AutoPanApi` 是 W.06.07 `PointerApi` 的成员，不新增槽位、不改 `MODULE_ORDER`。`minimap.mount(host)` 与 `nest.mountCard(host)` 分别由 `cmd.mountSlot` 转交；模块之间只用 EngineCtx 接口。
- `cmd` 与 `life` 是每个 EngineCtx 实例固定提供的引擎门面，不随工厂省略；已有各模块槽位继续可选。未提供工厂时槽位为空，命令走 §4.2 的空行为；测试仍可注入空模块验证 K421 原组装/销毁顺序。
- 兼容性：新生产工厂按上述完整接口返回；引擎转发新能力时仍须方法级判空（例如 mount、bind、highlight）。K421 既有测试工厂允许只提供 dispose 或旧的 resync，不得为适配新增方法改写 stubModules、日志、逆序销毁栈或原断言。ctxKeys 将既有 18 个槽位全部映射到同一个 EngineCtx 实例，工厂返回后再赋值；构造中不缓存后序模块，使用时读取 ctx 槽位。命令、fullSyncTask/resync/ghost等旧Extra访问同步改为同一ctx来源，不残留两个槽路由。
- `cmd` 在创建任何模块之前初始化为同一个稳定命令对象，`ctx.cmd()` 始终返回它。命令执行时读取当前模块，构造期间无模块时按 §4.2 的既有空行为；不返回尚未初始化的 this.cmd。`life` 同样先于工厂创建，不重放历史通知，返回的退订函数幂等。
- 评审与验收：七叶只负责各自 Vitest/jsdom 编号，W.06.17 接收真实 Canvas 与真实模块的组合回归。所有 Playwright/e2e/visual 编号均由 W.12 第⑫片接收并拥有相应 spec；性能预算由 W.11 接收。W.12 当前冻结只代表单元设施已交付，浏览器与基准设施未就绪时保留待验收记录，不提前记为通过。

### 4.5 交互共用文案（W.06.07 唯一维护者）

W.06.07 在 `web/src/lib/i18n/zh.ts` 登记下列 keys；其他交互叶只能通过 `deps.t` 使用，不改文案表，也不在代码写中文字面量。表是本片交付清单，含 `canvas.interact.*`、`canvas.peek.*`、`canvas.run.*` 与 group label；已有键不重复覆盖。预检失败 `Precheck` 的 `textKey`/vars 原样传给 `deps.t`。`DispatchResult.blocked` 仅有 reason，没有 textKey：优先复用同一操作保存的失败预检，否则所有模块调用 `ctx.blockedTextKey(reason)`；该方法是PrecheckReason的穷尽映射，readonly复用 `canvas.interact.readonly`，其余用 `canvas.interact.blocked.*`，并将reason中的下划线分隔词转成lowerCamel，以满足W.10 `KEY_RE`。不得自行拼键或改OpsApi/结果结构。已有 `common.scopeGone`、`common.undo`、`canvas.node.*` 继续复用。

| Key | 中文 | 使用叶 |
|---|---|---|
| `canvas.interact.readonly` | 现在不能编辑 | W.06.07/.08/.09 |
| `canvas.interact.offline` | 已断开，恢复后可以编辑 | W.06.09 |
| `canvas.interact.undo.empty` | 没有可撤销的操作 | W.06.09 |
| `canvas.interact.clip.empty` | 剪贴板里没有可以粘贴的节点 | W.06.09 |
| `canvas.interact.clip.tooLarge` | 选中的内容太多，不能复制 | W.06.09 |
| `canvas.interact.clip.skipped` | 有 {n} 个节点的类型在这里不可用，已跳过 | W.06.09 |
| `canvas.interact.delete.nodes` | 已删除 {n} 个节点 | W.06.09 |
| `canvas.interact.delete.edges` | 已删除连线 | W.06.09 |
| `canvas.interact.delete.notes` | 已删除便签 | W.06.09 |
| `canvas.interact.delete.frozen` | 有 {n} 个冻结的节点没有删除 | W.06.09 |
| `canvas.interact.group.needTwo` | 先选中至少 2 个节点 | W.06.09 |
| `canvas.interact.layout.empty` | 没有可以整理的节点 | W.06.11 |
| `canvas.interact.layout.frozen` | 有 {n} 个冻结的节点没有移动 | W.06.11 |
| `canvas.interact.link.replaced` | 已替换原来的连线 | W.06.08 |
| `canvas.interact.link.disconnected` | 已断开连线 | W.06.08 |
| `canvas.interact.link.disconnectedCount` | 已断开 {n} 条连线 | W.06.08 |
| `canvas.interact.link.willReplace` | 将替换原连线 | W.06.08 |
| `canvas.interact.link.assign` | 逐项执行 | W.06.08 |
| `canvas.interact.link.sourceGone` | 源节点已被删除 | W.06.08 |
| `canvas.interact.link.addIncompatible` | 类型不兼容，已放在旁边 | W.06.07 |
| `canvas.interact.kbd.output` | 选择输出端口：{name} · {type} | W.06.09 |
| `canvas.interact.kbd.noTarget` | 没有能接的端口 | W.06.09 |
| `canvas.interact.kbd.target` | 连到 {node} 的 {port}（{i} / {n}） | W.06.09 |
| `canvas.interact.kbd.connected` | 已连接 | W.06.09 |
| `canvas.interact.kbd.cancelled` | 已取消连线 | W.06.09 |
| `canvas.interact.clip.copied` | 已复制 {n} 个节点 | W.06.09 |
| `canvas.group.label` | 子图 | W.06.09 |
| `canvas.interact.link.deleted` | 已删除连线 | W.06.08 |
| `canvas.interact.link.insert` | 插入节点 | W.06.08 |
| `canvas.interact.link.delete` | 删除连线 | W.06.08 |
| `canvas.interact.blocked.frozen` | 节点已冻结，不能修改 | W.06.07/.08/.09 |
| `canvas.interact.blocked.paramLocked` | 参数已锁定，不能修改 | W.06.07/.08/.09 |
| `canvas.interact.blocked.unknownType` | 未知节点类型 | W.06.07/.08/.09 |
| `canvas.interact.blocked.noPort` | 端口不存在 | W.06.07/.08/.09 |
| `canvas.interact.blocked.direction` | 端口方向不匹配 | W.06.07/.08/.09 |
| `canvas.interact.blocked.crossScope` | 不能跨层连线 | W.06.07/.08/.09 |
| `canvas.interact.blocked.incompatible` | 端口类型不兼容 | W.06.07/.08/.09 |
| `canvas.interact.blocked.cycle` | 环只能通过循环节点形成 | W.06.07/.08/.09 |
| `canvas.interact.blocked.duplicateEdge` | 连线已存在 | W.06.07/.08/.09 |
| `canvas.interact.blocked.groupInvalid` | 当前选择不能打包为子图 | W.06.07/.09 |
| `canvas.interact.blocked.labelLength` | 名称长度不符合要求 | W.06.07/.09 |
| `canvas.interact.blocked.tooManyTags` | 标签数量超过上限 | W.06.07/.09 |
| `canvas.peek.aria` | {name} 的预览 | W.06.13 |
| `canvas.peek.close` | 关闭预览 | W.06.13 |
| `canvas.peek.root` | 根图 | W.06.13 |
| `canvas.peek.count` | {nodes} 个节点 · {edges} 条连线 | W.06.13 |
| `canvas.peek.subCount` | {name} · {n} 个节点 | W.06.13 |
| `canvas.peek.back` | 回到「{name}」 | W.06.13 |
| `canvas.peek.children` | 里面还有 | W.06.13 |
| `canvas.peek.readonly` | 只读预览 · 运行状态实时刷新 | W.06.13 |
| `canvas.peek.tree` | 在结构树中定位 | W.06.13 |
| `canvas.peek.enter` | 进入编辑 ↵ | W.06.13 |
| `canvas.peek.state.running` | 运行中 | W.06.13 |
| `canvas.peek.state.waiting` | 等待中 | W.06.13 |
| `canvas.peek.state.failed` | 失败 | W.06.13 |
| `canvas.peek.state.done` | 已完成 | W.06.13 |
| `canvas.peek.state.idle` | 待运行 | W.06.13 |
| `canvas.run.queued` | 排队中 | W.06.15 |
| `canvas.run.queuedAhead` | 排队中 · 前面 {n} 个 | W.06.15 |
| `canvas.run.parts` | {done} / {total} 份 | W.06.15 |
| `canvas.run.waiting` | 等待审批 · {time} | W.06.15 |
| `canvas.run.seconds` | {seconds}s | W.06.15 |
| `canvas.run.cached` | 缓存 | W.06.15 |

`blockedTextKey(reason)` 对 `PrecheckReason` 做穷尽映射：`readonly` → `canvas.interact.readonly`；`frozen`、`param_locked`、`unknown_type`、`no_port`、`direction`、`cross_scope`、`incompatible`、`cycle`、`duplicate_edge`、`group_invalid`、`label_length`、`too_many_tags` 分别映射到本表对应blocked条目。命名符合 W.10 `KEY_RE`，reason 中 `_` 后的字母转大写（如 `param_locked` → `paramLocked`）；无 `_` 的保持原名。W.06.07 唯一实现，其他叶只调用 `ctx.blockedTextKey(reason)`。W0607-T24 放在 `web/src/canvas/core/engine.test.ts`，逐项断言映射及 `zh.ts` 键存在；不改 `W.10` 或 `zh.test.ts`。

`blocked.reason='readonly'` 复用 `canvas.interact.readonly`（离线复用 offline），其他 reason 经 `ctx.blockedTextKey(reason)` 映射到上表 lowerCamel 键；交互叶不得重复实现转换。撤销 action 复用 `common.undo`；若该键尚缺，由 W.06.07 在本次唯一文案白名单内补齐“撤销”。运行 round/上次/重跑等由既有 NodeLayer 的 `canvas.node.*` 渲染，不新增第二套运行标签。类型名、节点名、版本/pin 与服务端 error.message/note 是数据，原样安全写入，不作中文字面量。

## 5. 数据结构
```
div.hx-canvas[tabindex=0][role=application]   ← 根；.lod-2 / .lod-3（W.06.05）；.is-zooming .is-panning .is-linking .is-readonly .is-pan-tool
├─ div.hx-canvas__bg                           ← 网格、光晕、颗粒、暗角、指针柔光（W.06.02，U.10.01、U.23-R7）
├─ div.hx-world                                 ← 唯一写 transform 的元素（U.17-R1）
│  ├─ svg.hx-edges > g.hx-edges__base, g.hx-edges__flow, g.hx-edges__ghost, path.hx-edges__preview
│  ├─ div.hx-notes                              ← 便签：连线之上、节点之下
│  ├─ div.hx-nodes
│  ├─ div.hx-ghosts                             ← 幽灵节点（W.06.14）
│  └─ div.hx-world__ui                           ← z：--hx-z-canvas-ui
└─ div.hx-canvas__ui                             ← 屏幕坐标叠加物；z：--hx-z-canvas-ui
```

## 6. 行为

### 6.1 组装顺序
`engine.ts` 构造时依次创建：frame → scene → geom（W.06.10）→ pool（W.06.06）→ viewport（W.06.02）→ lod（W.06.05）→ nodes（W.06.03）→ edges（W.06.04）→ sel / drag / drop（W.06.07）→ link（W.06.08）→ thumbs、minimap（W.06.12）→ nest（W.06.13）→ ghost（W.06.14）→ runBridge（W.06.15）→ layout（W.06.11）→ keyboard（W.06.09）→ pointer 路由（W.06.07，最后挂监听）。顺序与工厂槽位集合保持K421不变；AutoPan由pointer内部持有。销毁顺序相反。

### 6.2 每帧的处理顺序
所有 DOM 写入都在 `requestAnimationFrame` 里、按下列阶段执行；没有脏数据时不申请帧（`U.17-R3`）。

| 阶段 | 谁 | 做什么 |
|---|---|---|
| `input` | W.06.07、W.06.08 | 取最新一次 `pointermove`，算拖动位移、拖线端点、框选框 |
| `view` | W.06.02 | 写世界容器 `transform`、网格 `background-*`；帧末 `view.actions.setView` |
| `struct` | W.06.03、W.06.04、W.06.06 | 换层、整图替换、增删元素（`change.full`、`scopes`） |
| `patch` | W.06.03、W.06.04、W.06.14 | 改动过的节点、连线、便签的内容与位置；选中环；幽灵元素与提议条 |
| `run` | W.06.15 | 合并后的运行状态写进节点和连线 |
| `geom` | W.06.04 | 受影响连线的 `d`（只算相连的，`U.17-R4`） |
| `cull` | W.06.05 | 视口裁剪（> 150 节点时） |
| `overlay` | W.06.07、W.06.08、W.06.14 | 框选框、对齐线、吸附光环、拖线预览、AI 光标 |
同一帧里先全部计算再写 DOM；帧任务里不读布局（不调 `getBoundingClientRect`、`offsetWidth`，`U.17-R2`）。视口尺寸只来自 `ResizeObserver`（W.06.02）。

### 6.3 store 订阅（W.06.01 负责接线，处理在各模块）
| 来源 | 订阅 | 交给 |
|---|---|---|
| graph `change` | `subscribe(s => s.change)` | 转成 `SceneChange`；`full` 先通知`life.onFull`再全量同步。`groupId===drag.activeGroup()`时被拖节点与便签的位置不从store回写；模型远端修改由nodes.flash显示 |
| view `scope` | `subscribe(s => s.scope)` | 先通知`life.onScope(from,to)`取消局部手势/动画，再执行 §6.4 换层 |
| view `view` | `subscribe(s => s.view)` | 只在别人改了 store 时（切层恢复）`viewport.apply` |
| ui `selections.get(selectionKey)` | 选择器 + 引用相等 | `nodes` / `edges` 画选中 |
| ui `tool`、`net`、`layout.fitInsets` | 选择器 | 光标样式、只读、适应画布避让 |
| catalog `defs.registryHash` | 选择器 | 全部节点重算 `shape`，`sig` 变了的重建 |
| catalog `libSigs` | 选择器 + 引用相等 | 只有 `ref` 的子图引用节点重算 `shape`（`W.06.10` §6.2，K145） |
| model（W.06.14）、run `live`（W.06.15） | 各自接口 | 各叶子 |
| theme | `deps.theme.subscribe` | 缩略图、小地图重画；`motion` 变化时转场与流动动画按新开关 |

### 6.4 换层
URL变化 → 工作区`setLocation` → view `enterScope(scope)` → 引擎收到scope变化：
1. 先通知 `life.onScope(from,to)`，取消拖动、框选、拖线、键盘连线和布局动画（换层不提交整理），再 `nest.beforeSwitch(from,to)` 记录转场原点。通知发生时 view store 已含新 scope，依赖旧 scope 的清理必须用回调参数和手势保存的旧文档/层，不能从 ctx.scope() 猜旧值。
2. `pool.switchScope(from,to)`摘挂元素；nodes/edges全量同步；`runBridge.resync()`、`ghost.sync()`补写当前层投影。
3. 需要适配时经稳定`cmd.fit({animate:false})`，否则`viewport.apply(view)`。
4. `nest.afterSwitch(from,to)`播放转场；返回时选择并闪刚离开的容器节点。

绑定/解绑由 W.06.07 接线，次序固定：先退订旧 store；保持旧 `ctx.doc()` 与旧 DOM 池可用时，调用 `runBridge?.bind?.(null)` 并通知 `life.onBind(null)`，取消旧手势、预览、定时器、运行态及排队回调；再清空 live/pending、切换 doc 和 DOM 池。新文档未 ready 时 RunBridge 保持 null，不通知非空 onBind；首次变为 ready 时调用 `runBridge?.bind?.(doc)`、通知 `life.onBind(doc)`，在 struct 阶段先 nodes/edges 全量同步，再 `runBridge?.resync?.()`。同一 doc 从 ready 退回 loading/error 时也先解绑交互与运行订阅，恢复 ready 后重新绑定，不沿用旧投影。`change.full` 在同步前通知 `life.onFull`，随后 DOM 同步与投影 resync；完整替换不会先提交正在取消的整理。绑定代次保护旧帧任务、fit Promise 和旧 store 回调，A→B→A 也不能让第一份 A 的迟到工作写入当前 A。destroy 先按上述顺序解绑（仍可访问旧图），再 frame.dispose 和 K421 既有逆序 dispose，最后清除 life 订阅；不得改变模块销毁日志顺序。

### 6.5 用户修改怎么出去
| 操作 | 调用 | 叶子 |
|---|---|---|
| 拖动节点 / 便签 | 纯节点拖动用 `ops.gesture('drag', revert)` → `update(move_nodes)`（按 W.05 节流）→ `end()`；含便签拖动不建 gesture，松开时一次 `dispatch([move_nodes?, update_note…], {groupId})` | W.06.07 |
| 方向键移动 | `drag.moveBy` → 一次 `dispatch(move_nodes)` | W.06.09 |
| 连线、断线、改接 | `ops.canConnect` 预检 → `dispatch(connect / disconnect)` | W.06.08 |
| 节点上的参数 | `dispatch(set_param)`；数字拖动、滑块用 `gesture('step' / 'slide')` | W.06.03 |
| 从节点库放下、快速添加 | `dispatch([add_node, connect?])` 一批 | W.06.07 |
| 删除、复制、粘贴、打包、解散 | `dispatch` 一批 | W.06.09 |
| 整理布局 | `dispatch(move_nodes)` 一批 | W.06.11 |
用户动作只形成一个可撤销 group：纯节点 gesture 由 W.05 聚合它的 update/end；含便签的混合拖动由一次 Op 数组 dispatch 提交。鼠标、菜单、快捷键各自允许的提交批次见对应叶，不能以分开的 group 破坏同一拖动的撤销原子性。引擎不直接写 graph store（INV-08）。

### 6.6 只读
`ctx.readonly()` = `deps.kind ∈ {replay, library}` 或 `doc.stores.readonly` 或 `doc.ops === null` 或 `canvasReadonly(ui)`（`U.14.05`）。只读时：拖动节点、连线、内联控件、删除、粘贴、放下全部不可用（控件 `disabled`，指针不进入这些模式）；平移、缩放、悬停提示照常；选中只在 `selectionKey ≠ null` 时可用（预览浮层不能选中，`U.13.06-R1`）。

### 6.7 规则
| 编号 | 规则 |
|---|---|
| W.06-R1 | `canvas/core/**` 只 import `W.01-R6` 允许的内容；不 import `react`、`react-dom`、`zustand/react`、`@/shell/**`、`@/panels/**`、`@/components/**`、`@/ops/**` 的实现（只能 import `@/ops/types`） |
| W.06-R2 | 一个画布实例一个引擎；模块里没有可变的模块级变量（常量除外），主画布、回放画布、子图库预览的引擎可以同时存在、互不影响；预览浮层属于主画布引擎，不另建引擎（K103） |
| W.06-R3 | 平移、缩放、拖动、框选、拖线、运行状态更新期间：不调用任何 React `setState`，只写 DOM；对 store 的写入只有 `view.actions.setView`（每帧最多一次）和 `OpsApi.gesture().update`（`W.05` 节流到 250ms） |
| W.06-R4 | 写样式只写令牌引用和几何值（`G.06.03-R9`）：`el.style.transform`、`el.style.setProperty('--_x', 'var(--hx-…)')`、`d`、`width` / `height`（几何）；颜色、字号、阴影、时长一律在 CSS 里用令牌 |
| W.06-R5 | 用户和模型写的文字（显示名、参数值、便签、提示）只用 `textContent` / `setAttribute` 写入；不对数据拼 `innerHTML` |
| W.06-R6 | 判断指针点到什么：`pointerdown` 用 `event.target`；`click`、`dblclick`、`pointerup` 用 `document.elementFromPoint`（`W.01-R11`）；拖线吸附、框选用几何计算 |
| W.06-R7 | 所有 JS 动画（视图过渡、转场、闪烁）在 `deps.theme.reducedMotion()` 为真时按 `U.07.04` 的替代处理 |
| W.06-R8 | 界面文字只来自 `deps.t`（`W.10`）：引擎自己写的键以 `canvas.` 或 `common.` 开头；`OpsApi` 预检返回的 `textKey`（`ops.precheck.*`、`assign.*`）原样传入 `deps.t`；用词以 `P.06` 为准（`P.09` K159） |
| W.06-R9 | 一个帧任务抛错不影响其他任务：捕获、`console.error`（同一任务名每分钟最多一次），下一帧对当前层做一次全量同步 |
| W.06-R10 | 节点可以用键盘到达（`Tab`，`W.06.09`）；节点和连线都有可访问名称（`U.16` §3）：节点 `role="group"`、`aria-label` = "{类型} {名称}，{状态}，{N} 个输入、{M} 个输出"；连线逐条的键盘编辑走列表视图（`U.16` §4，K105） |
| W.06-R11 | W.06.07 提供交互共用 API、引擎命令与生命周期接缝、便签兼容增量和 §4.5 文案；后序交互叶不改共享文件。W.06.17 唯一负责交互工厂的生产 Canvas 注入及真实模块组合回归。浏览器 spec 与执行归 W.12 第⑫片，性能归 W.11；空工厂仍按 K421 行为。 |

## 7. 不变量
- 世界容器是唯一按视图变换的元素；节点位置只写 `translate3d`（`U.17-R1`、`R4`）。
- 画布上显示的每个节点、连线、便签都属于当前层，且都在 `ctx.model()` 里；拖动结束后 `ctx.live` 为空。
- 引擎没有任何直接修改图数据的代码路径；所有修改都经过 `OpsApi`。
- 同一时刻最多一个指针模式（平移 / 拖动 / 框选 / 拖线 / 控件拖动）在进行。
- `destroy()` 之后：没有残留的事件监听、定时器、`ResizeObserver`、`rAF`、store 订阅。

## 8. 错误处理
| 情况 | 处理 |
|---|---|
| 节点类型的 NodeDef 还没加载或不存在 | `shape.known=false`：按紧凑宽度画只有头部的占位节点，类型行写"未知节点类型"，同时 `catalog.actions.nodeDef(type)`；加载后重建 |
| `dispatch` 结果为 `blocked` | 复用已有失败Precheck的textKey/vars，缺预检时调用 `ctx.blockedTextKey(reason)`，在指针旁显示1.6秒；DispatchResult没有textKey |
| `dispatch` 结果为 `rejected` / `dropped` / `proposal` | 提示由 `W.05` 负责，引擎只恢复视觉（拖动回到 store 里的位置） |
| 帧任务抛错 | W.06-R9 |
| store 里的选中引用了已不存在的元素 | 画的时候跳过；清理由工作区调 `pruneSelection`（`W.03.03`） |

## 9. 性能与资源
| 场景（200 节点、300 连线） | 预算 |
|---|---|
| 平移、缩放、拖动、拖线、框选 | 60fps，单帧脚本 ≤ 8ms；拖 1 个节点 ≤ 1ms，拖 20 个 ≤ 3ms；拖线命中 ≤ 2ms |
| 增删节点、撤销后画面更新 | ≤ 16ms |
| 进入 / 返回子图（不含转场） | ≤ 100ms（`U.17` §1） |
| 30 个节点同时运行 | 60fps，每帧合并一次（W.06.15） |
| 1000 节点 | 平移 ≥ 30fps |
| 期间 React 提交 | 0（缩放停下后的缩放百分比 1 次除外，`W.03.02`） |
| 内存 | 反复创建、删除 200 节点 10 次，堆不持续增长 |

## 10. 验收标准
1. 18 个叶子（其中 ⑪c 七个交互模块叶 + 一个片内静态质量收口叶）的验收全部通过。
2. 200 节点、300 连线的基准图上：平移 1 秒、滚轮缩放 1 秒、拖动节点 1 秒、拖线 1 秒、框选 1 秒，Performance 录制无掉帧段、无 > 50ms 长任务、无强制同步布局，React Profiler 提交次数为 0（`Q.08`、`W.11`）。
3. 主画布与回放画布（或子图库预览）同时存在：两个引擎互不影响，关闭后没有残留监听（`W0601-T8`）。
4. ESLint：`canvas/core/` 下 import `react` 或 `@/ops/queue` 报错（`W.01` §4）。
5. 断开服务 3 秒后画布不能拖动和编辑，可以平移缩放；恢复后可以编辑（`U.14.05`）。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | K459：新增W.06.16生产装配修复叶，明确Canvas入口必须注入已交付基础模块并加载渲染CSS | ⑪c开放前真实生产路径核对发现geom/pool/vp及样式入口缺失，不通过修改模块算法修补接线 |
| 2026-12-09 | K467：W.06.07提供blockedTextKey总映射并将reason下划线转lowerCamel；W0607-T24固定在engine.test.ts，不改W10-T13 | 领取时发现已有KEY_RE只允许字母/数字；避免白名单外调整W.10 |
| 2026-12-10 | 新增 W.06.18 ⑪c 静态质量收口叶；实施顺序更新为 `.15 → .18 → .17`，只格式化已交付的 minimap/nest 文件并修正 nest.css 令牌，不新增模块 | P.09 K469 / Q111；旧叶已固定 base/head，片级 lint 发现跨叶既有文件需单独授权收口 |
| 2026-12-09 | K462/K466：W.06.07先提供共享接口、命令/life、便签兼容与共用文案；W.06.17限两文件生产注入与真实模块组合；七叶浏览器spec和执行归W.12第⑫片，性能归W.11 | ⑪c共享文件单一所有者；W.12当前只冻结单元设施，不能把组合单测记为浏览器/性能通过 |
| 2026-11-23 | 首版：目录、共用类型、模块接口、帧阶段、订阅表 | 第 6 棒；`P.09` K94–K101 |
| 2026-11-23 | `CanvasKind` 去掉 `peek`（预览浮层是 canvas 简化图）；接口补 `CanvasKeys.overlay`、`PointerApi.last`、`DragApi.moveBy` 的 `groupId`、`Geom.forModel`、`NestApi.docSwitched`、`cmd.exec`、`tree.locate`；§6.2 `patch` 阶段加 W.06.14；§6.4 第 2 步补 `runBridge.resync`、`ghost.sync`；R2、R10 措辞 | 第 7 棒写 `W.06.09`–`W.06.15`；`P.09` K103–K105 |
| 2026-11-23 | §4.2 `addNode` 的 `d` 加 `meta`；新增引擎命令 `addNote` | 第 8 棒写 `W.07.02`、`W.07.11`；`P.09` K111、K114 |
| 2026-11-23 | §6.3 订阅表加 catalog `libSigs`（只有 `ref` 的子图引用的端口签名，替代 K104 的临时做法） | 第 9 棒写 `W.09.02`；`P.09` K145 |
| 2026-11-23 | R8 与 §4.2 `EngineDeps.t` 注释：允许 `common.` 键，预检的 `textKey` 原样传入 | 第 10 棒写 `W.10`；`P.09` K159 |
| 2026-12-06 | K420：按 G.04.06 将 DOM 骨架的 `hx-world-ui`、`hx-canvas-ui` 统一为 `hx-world__ui`、`hx-canvas__ui`；相关交互文档同步引用 | `P.09` K420；W.06.01 Q41 |
| 2026-12-06 | K421：`CanvasEngine` 增加可选 `modules?: Partial<ModuleFactories>` 注入点，未提供的模块在 `EngineCtx` 上缺省并按空操作处理；W.06.01 测试注入空实现，后续叶子沿用该接口 | `P.09` K421；W.06.01 Q43 |
| 2026-12-07 | K434：`CanvasEngine.boundDoc()` 纳入公共引擎接口；未注入的 minimap/nest 保持空操作，但工厂接口预留 `mount(host)` / `mountCard(host)` 供 W.06.12/W.06.13 接线；W.06.01 的性能摇树证据归 W.11 §6.7 | `P.09` K434；沟通.md Q67 |
