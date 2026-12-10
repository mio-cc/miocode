# W.06.17 生产交互装配

| 项 | 内容 |
|---|---|
| 编号 | W.06.17 |
| 类型 | 实施 |
| 上级 | W.06 画布引擎 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | W.06.16 已冻结生产基础装配；设计方对代码 main `9a8b074` 的 Canvas/Engine/NoteLayer 只读核对；`P.09` K462、K466 |
| 最后修改 | 2026-12-10 |

## 1. 职责
把⑪c七叶交付的真实交互工厂和样式接进生产 `Canvas`，补齐节点/便签局部组合的移动与标记分发，并用真实 `Canvas`、`CanvasEngine` 和全部已交付模块做组合回归。按 K473，仅为 W0617-T2 增补 `pointer.ts` 的 idle `LinkCtl.hover` 路由接缝；既有 W.06.07/W.06.08 叶子的 `base/head` 不变。片名 `m1-canvas-interact`，本叶是该片最后一叶。

## 2. 不做什么
| 不做 | 归谁 |
|---|---|
| EngineCtx、命令门面、life、18槽映射与绑定接线 | W.06.07 |
| 指针、选择、拖动、放下、便签兼容方法与交互共用文案 | W.06.07；本叶按 K473 仅为 idle `LinkCtl.hover` 增加指针转发接缝，不改变其他指针行为 |
| 连线、布局、小地图、子图、键盘、运行投影算法 | W.06.08/.11/.12/.13/.09/.15 |
| 幽灵预览工厂 | W.06.14，M4；M1 保持未注入 |
| 浏览器命中、真实捕获、e2e、截图基线 | W.12 第⑫片 |
| 帧率、Profiler、性能预算 | W.11 |

## 3. 继承的上级约束
`W.06` §4.2–§4.5、§6、R1–R11；`W.06.16` 的生产基础工厂、五份渲染 CSS 与局部组合；`W.06.07` 的 NoteLayer.moveEl/setMark、PointerApi.autoPan 和 EngineLife；`W.06.08` 的 LinkCtl；`W.06.11` 的 LayoutApi；`W.06.12` 的 ThumbPainter/MinimapApi；`W.06.13` 的 NestModuleApi；`W.06.09` 的 KeyboardApi；`W.06.15` 的 RunBridge.bind/resync；`W.01-R9`、`W.12` §6.1–§6.3；`G.02.06-R17`、R21、R24；`P.09` K421、K459、K466。

## 4. 接口
不新增公开接口。保留 `CanvasProps`、`CanvasProvider`、`useCanvasCommands`、`useCanvasEvent` 与既有 props/provider/events/bind 语义。

`Canvas.tsx` 的工厂表追加如下真实函数，仍由 Engine 的既有 MODULE_ORDER 决定创建顺序，不能按对象字面量顺序另排：

| 槽 | 工厂 |
|---|---|
| sel | createSelection |
| drag | createDrag |
| drop | createDrop |
| link | createLink |
| thumbs | createThumbPainter |
| minimap | createMinimap |
| nest | createNest |
| runBridge | createRunBridge |
| layout | createTidy |
| keyboard | createKeyboard |
| pointer | createPointer |

W.06.16 的 geom/pool/vp/lod/nodes/edges 保留；nodes 仍由本文件的 `createNodeNoteLayer` 局部组合提供。没有第二套手动 bind/订阅接线：Engine 调 RunBridge.bind 和 life 的次序已由 W.06.07 实现，本叶只注入工厂。

## 5. 数据结构
不增加产品状态或全局单例。测试夹具全部放在新增的组合测试文件内，不扩大通用 kit 的白名单。

## 6. 行为

### 6.1 工厂与样式入口
1. 在生产 `Canvas` 导入并注入 §4 的11个工厂；不在 Canvas 中复制模块实现，不依赖 React 状态逐帧更新。
2. 保留已有 node/edge/note/widgets/lod 五份 CSS；追加 `core/interact/interact.css`、`core/interact/link.css`、`core/interact/keyboard.css`、`core/minimap/minimap.css`、`core/nest/nest.css`。background.css 仍由既有背景模块加载，不再创建第二个 viewport/background。
3. 每个 Canvas 实例各建一套模块；replay/library 的只读与 keys=null 行为继续由现有依赖和模块处理，不复用主画布的模块实例。

### 6.2 节点和便签局部组合
1. createNodeLayer/createNoteLayer 各创建一次；sync 仍同时交给两层。
2. `moveEl(id)` 在调用时按当前 `ctx.model().nodes.has(id)` / `notes.has(id)` 分发给对应层；不存在的 ID 忽略。便签层方法由 W.06.07 先行提供。
3. `setMark(id, mark, on)` 对节点原样委托；便签仅委托 selected/marquee/dragging 三种标记，其余 mark 忽略。不通过 DOM 类名猜记录种类，不让便签调用 NodeLayer 的运行/缩略图方法。
4. 其余 NodeLayer 方法仍只交给节点；dispose 保持 notes 先、nodes 后。root pointer、键盘和生命周期监听均由真实模块自行持有并释放。

### 6.3 真实组合回归
挂载真实 Canvas/Provider，使用真实 Engine 和本片工厂；允许对外部 stores/ops、网络、浏览器缺失能力、时钟和 raf 使用确定替身。不能 mock CanvasEngine、模块工厂或局部组合来证明装配成功，不能读取私有 ctx、私有字段或只断言工厂名字。

从 DOM、公开命令与事件、受控 stores/ops 观察路径。换文档测试包含 A→null、未 ready B、ready B、B→A；A/B 可复用同一 ULID，保留旧 run 回调并故意迟到，断言不会污染当前投影。jsdom 的命中/capture/2d/animate 替身只给确定输入；测试结论限于接线与组合行为。

## 7. 不变量
- 既有18槽及正序创建/逆序销毁顺序不变；M1 ghost 为空。
- Canvas 不直接解析运行事件、不改 graph store、不创建第二个交互路由或自动平移循环。
- 所有生产 CSS 都从真实入口可达；模块样式内容在各叶白名单内维护。
- 卸载、重挂后不残留订阅、指针监听、按键、timer、observer 或 raf。

## 8. 错误处理
模块的失败、只读、缺能力按 W.06 父文档和对应叶处理。本叶发现接口与已交付实现不一致时按 G.02.03 上报，由设计方分配修复，不能越过两文件白名单修模块、工具或测试断言。

## 9. 性能与资源
沿用 W.06 §9。组合单元测试不证明帧率、布局、真实捕获或像素；性能由 W.11，浏览器行为由 W.12 第⑫片接收。

## 10. 验收标准
1. 生产 Canvas 中选择、纯节点拖动、便签/混合拖动、连线与中点按钮、键盘/布局、mini/nest 挂载和运行状态均走真实工厂。
2. 便签和节点的 moveEl/setMark 正确分发；混合移动一次 dispatch、一个撤销组。
3. 换文档、退回未 ready、卸载不会残留旧图交互或运行态，旧回调不能写新图。
4. 原 W.06.16 的真实基础装配回归和原 Canvas 行为测试保持原样并通过。
5. 浏览器/性能递延条目在 W.12/W.11 有对应接收记录，不能记为本叶已通过。

### 实施卡
- 要建 / 要改的文件：`web/src/canvas/Canvas.tsx`、`web/src/canvas/Canvas.interact.assembly.test.tsx`、`web/src/canvas/Canvas.assembly.test.tsx`、`web/src/canvas/core/interact/pointer.ts`。
- 不许碰的文件：`web/src/canvas/core/`（仅上列逐项授权的 `pointer.ts` 是例外，其余仍禁止）、`web/src/canvas/Canvas.test.tsx`、`web/src/state/`、`web/src/ops/`、`web/src/lib/i18n/`、`web/tests/`、`web/package.json`、`web/pnpm-lock.yaml`、`schema/`、`gen/`、`tools/`。
- `Canvas.assembly.test.tsx` 仅允许在测试 fixture setup/teardown 中提供并清理 ThumbPainter 所需的 CSS 自定义属性：`--hx-bg-1`、`--hx-line-3`、`--hx-text-3`、`--hx-text-1`、`--hx-accent`、`--hx-ok`、`--hx-wait`、`--hx-danger`。仅消除 jsdom 未加载生产主题 CSS 时的缺令牌警告；不得改现有断言、console 断言、测试名称或编号，不改生产模块。新增的 `Canvas.interact.assembly.test.tsx` 可使用相同的测试夹具准备。
- `pointer.ts` 是本卡唯一 `core/` 例外，仅允许在 `createPointer.onMove` 的 `active === null` 分支调用 `ctx.link?.hover(at(e), s)`；不改 active link/control、pointerdown/up、选择、平移、自动平移、其他模块或既有单测。此调用不申请帧、不变更指针模式。
- 函数签名：沿用 §4 与现有 Canvas 公开接口；仅扩展生产工厂表、CSS imports、局部组合的 moveEl/setMark，并应用上条 K473 指针转发例外。
- 测试用例（Vitest/jsdom，新增文件统一使用真实被测模块）：
  - `W0617-T1 选择与拖动组合`：真实根 pointer 命中节点、便签并加选/框选；纯节点拖动走 gesture，混合拖动同步更新两种 DOM，松开一次 dispatch 含 move_nodes/update_note 且同组；公开 undo 入口调用一次后由受控 ops/store 回放原位置，两种 DOM 均恢复。
  - `W0617-T2 连线和按钮路由`：真实根 pointer 从实际渲染的端口拖线并提交；松开后在无活动指针模式时悬停已渲染连线热区，真实 LinkCtl/edgeTools 显示中点按钮；`elementFromPoint` 命中按钮后分别由 `clickTool` 消费插入/删除，不引发空白选择或平移。拖线端点、连线热区和当前 view 坐标从真实渲染 DOM/路径派生，不猜 `LAYOUT` 数值、不读取私有 `EngineCtx`。
  - `W0617-T3 命令与布局中断`：公开 cmd.exec('layout.tidy') 经真实 keyboard→cmd.tidy→layout；动画中根 pointerdown/wheel 或有效快捷键只 finish 一次，提交后原输入继续；换层/full 取消且不提交。
  - `W0617-T4 挂载与子图`：公开 cmd.mountSlot('minimap'/'nestCard') 创建真实 canvas，点击产生导航/视图变化；公开 peek/closePeek 创建/关闭预览，解除函数清自身 DOM/observer，外部 host 的其他元素不被改。
  - `W0617-T5 RunBridge生产绑定`：真实 run 投影写 DOM；A→null 和未 ready B 时旧运行样式/flow/wait 清除；B ready 后 struct 完成才投影；B→A 与复用相同 ULID 时旧 store/帧回调无效，新投影不丢失。
  - `W0617-T6 多实例与资源回收`：主画布与只读画布互不影响；卸载再挂后的单次输入只触发一次处理；旧 keys/store/timer/observer/raf 均释放。
  - `W0617-T7 样式入口`：检查真实 Canvas 的 import 依赖包含既有五份渲染 CSS 和新增五份交互 CSS，引用文件均存在；生产 build 确认从该入口打包，不用 jsdom 假像素证明视觉通过。
  - `W0617-T8 既有行为兼容`：stores=null、显式 stores、Provider 命令登记、导航/审批事件转发继续有效，replay/library 编辑被阻止但导航可用；同时运行原 Canvas.test.tsx、Canvas.assembly.test.tsx，原断言不改。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：W0607-T20、W0608-T15、W0609-T19、W0611-T13、W0612-T13、W0613-T16/T17、W0615-T16 全由 W.12 第⑫片拥有 spec 并执行；W0615-T14 的微基准与 S5，以及 W.06 §10 验收2的 S4，由 W.11 执行。
- 允许使用的依赖：既有 React、Vitest、jsdom 与已交付模块，无新增依赖。
- 禁止事项：G.02.05 全部；不改18槽顺序、不改模块算法（K473 明确授权的 `pointer.ts` idle `LinkCtl.hover` 转发除外）、原测试/断言、CSS内容、契约、工具、通用测试配置；任何测试不调用真实模型 API。
- 完成标志：G.14 适用条件；W0617-T1–T8、原基础装配/Canvas回归、片级 relay/O.02 全部通过，另一方独立验证与交叉评审完成；W.12/W.11 的递延验收保持待验记录。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-10 | R21 窄幅扩展白名单：旧 `Canvas.assembly.test.tsx` 仅可在 fixture setup/teardown 提供并清理 ThumbPainter 所需 CSS 令牌，原 W0616-T1/原断言保持不变；生产 minimap 模块不改 | W0617 接入真实 minimap 后原装配用例在 jsdom 缺生产主题 CSS 而触发已有缺令牌警告；按 P.09 K471 处理 |
| 2026-12-10 | K473 R21：实施卡增加 `pointer.ts` 唯一窄幅例外，仅在 idle `pointermove` 转发真实命中目标给 LinkCtl.hover；W0617-T2 组合覆盖拖线、空闲连线 hover 与中点按钮委托点击，已交付 `.07/.08` 范围不变 | `W.06.08` §6.6 的 idle hover 约定在生产 pointer 路由缺少转发，按 Q112 裁决 |
| 2026-12-09 | 首版已审：两文件生产注入、节点便签组合与真实模块回归；浏览器归⑫片，性能归W.11 | P.09 K466；W.12 当前仅单元设施冻结，生产App/API/SSE和浏览器前置尚未闭合 |
