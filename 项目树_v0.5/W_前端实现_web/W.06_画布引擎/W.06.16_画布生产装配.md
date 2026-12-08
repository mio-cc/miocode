# W.06.16 画布生产装配

| 项 | 内容 |
|---|---|
| 编号 | W.06.16 |
| 类型 | 实施 |
| 上级 | W.06 画布引擎 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | W.06 §4.4/§6.1、W.06.01、W.06.02、W.06.03、W.06.04、W.06.05、W.06.06、W.06.10；K459 |
| 最后修改 | 2026-12-09 |

## 1. 职责

修复已交付模块在 React 生产入口未完整装配的问题。独立片 `m1-canvas-assembly` 在第⑪b片之后、第⑪c片之前实施；复用现有模块，不在接线层重写渲染、几何或视图算法。

当前 `Canvas.tsx` 只注入 nodes、edges、lod，缺少 geom、pool、vp；`CanvasEngine` 按 K421 不创建缺省模块，所以生产路径缺少这些服务。node、edge、note、widgets、lod 五份样式没有加载入口。过去隔离模块测试通过不能证明生产组合有效，本叶补真实组合回归。

## 2. 不做什么

- 不修改 `core/engine.ts`、`core/types.ts` 或各模块实现；不改变模块公开接口、阈值、几何、样式内容。
- 不提前实现选择、拖动、连线交互、键盘、布局、小地图、嵌套或运行桥。
- 不新增依赖，不修改 lint、Vitest、构建工具、契约或生成物。
- 浏览器截图与完整用户流程仍由 W.12 第⑫片验收；本叶只用已具备的 Vitest/jsdom 和构建门禁验证组合。

## 3. 继承的上级约束

`W.06` §4.2–§4.4、§6.1、§6.6、§7；`W.06.01` §4.1、§6.2–§6.7；`W.01-R6`、`R10`；`W.12` §6.3、§6.8；`G.02.06-R14`、`R17`、`R21`；INV-08、INV-20。

## 4. 接口与接线

`CanvasEngine` 构造函数第三参数保持 `modules?: Partial<ModuleFactories>`。`Canvas.tsx` 使用现有公开导出：

```ts
import { createGeom } from './core/geom';
import { createPool } from './core/render/pool';
import { createViewport } from './core/view/viewport';
```

在已有 nodes、edges、lod 工厂组中追加 `geom: createGeom`、`pool: createPool`、`vp: createViewport`。nodes 槽位使用 Canvas.tsx 内的局部组合工厂：各创建一次现有 `createNodeLayer(ctx)` 与 `createNoteLayer(ctx)`（后者从 `./core/render/note` 导入），保留节点层全部方法，`sync(c)` 同时委托两层，`dispose()` 按相反顺序释放两层。便签为节点渲染模块所属子层，不新增 ModuleFactories 槽位，不修改 core 文件。实际创建顺序继续由 `MODULE_ORDER` 决定；不得用缺省空实现代替生产工厂。`createViewport` 内部已经创建 background、wheel、resize，本叶不重复安装它们。

在 `Canvas.tsx` 中统一导入已有的 `./core/render/node.css`、`edge.css`、`note.css`、`widgets.css`、`lod.css`。`background.css` 已由 background 模块导入，不重复添加。生产 CSS 文件内容不改。

## 5. 验证边界

新增 `Canvas.assembly.test.tsx`，与现有 mock 引擎的 `Canvas.test.tsx` 分开。可以替换路由、外部 store、ResizeObserver、rAF 和浏览器布局观测值；必须实际挂载 `Canvas`，使用真实 CanvasEngine 和真实 geom/pool/vp/nodes/edges/lod 工厂，不 mock 这些模块或复制它们的实现。所有 ID、NodeDef、图、状态以已有类型和公开工厂构造。

至少绑定包含两个可兼容节点、一条连线、一张便签的就绪文档。通过公开命令、DOM、view store 和资源解除行为证明接线有效；不访问私有 ctx、不依赖私有字段。样式入口可以静态检查上述五份 import，同时执行产品 build；jsdom 样式断言不算真实浏览器视觉验收。

## 6. 不变量

- 每个画布仍只有一个 CanvasEngine，已实现工厂各创建一次。
- 后续交互工厂未注入时继续按 K421 空操作；本叶只装配已经合并的模块。
- 销毁后无残留模块监听、ResizeObserver、rAF 或节点 DOM。

## 7. 验收标准

1. 经生产 Canvas 入口绑定测试文档后，有节点、便签和非空连线路径。
2. 公开视图命令和根元素滚轮能改变世界变换与 view store；缩放停下后 LOD 类与级别一致。
3. 五份渲染样式有生产加载入口，产品构建通过。
4. 卸载后资源均解除，重复挂载不积累监听。

### 实施卡

- 要建 / 要改的文件：`web/src/canvas/Canvas.tsx`、`web/src/canvas/Canvas.assembly.test.tsx`
- 说明：Canvas.tsx 只追加三个已有基础模块工厂的 import/注入、五份 CSS import，以及 §4 的节点/便签局部组合工厂（sync/dispose委托）；不改现有事件转发、Provider、store绑定或props语义。全部测试夹具与回归放在新增测试文件，既有测试不改。
- 不许碰的文件：`web/src/canvas/core/`、`web/src/state/`、`web/src/ops/`、`web/src/lib/protocol/`、`schema/`、`gen/`、`tools/`、`web/package.json`、`web/vitest.config.ts`、`web/src/canvas/Canvas.test.tsx`
- 测试用例（Vitest/jsdom；假时钟、假 rAF、假 ResizeObserver，真实 Canvas 与模块）：
  - `W0616-T1 生产组合渲染`：生产 Canvas 绑定两个节点、一条连线和一张便签；有对应 ID 的 DOM、节点位置与文档坐标一致、连线 d 非空；不 mock CanvasEngine/六个工厂
  - `W0616-T2 生产视图与 LOD`：公开 zoomBy、根元素 wheel 配合假帧改变世界 transform 和 view store；缩放停下后 lod-2/lod-3 正确切换；背景随视图更新
  - `W0616-T3 样式入口`：五份现有 render CSS 都通过生产 Canvas 入口导入；不以 jsdom computedStyle 代替截图验收，产品 build 另外按门禁执行
  - `W0616-T4 组合销毁`：卸载后 rAF/观察/滚轮监听解除，旧根上的 wheel 不再写 view store；再次挂载不会重复响应
- 允许使用的依赖：现有 React、Vitest、jsdom、测试工具与标准库；不新增依赖
- 禁止事项：`G.02.05` 全部；不修改已实现模块来适配本叶测试；不删、跳过或放宽既有测试
- 完成标志：本叶四项用例、独立验证与交叉评审、整片 relay slice 和适用 O.02 gates 全部通过

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 新建并改为已审，独立修复片 m1-canvas-assembly | K459；生产入口缺 geom/pool/vp 和五份渲染 CSS，真实组合测试此前未覆盖 |
| 2026-12-09 | nodes槽位在Canvas.tsx局部组合现有NodeLayer与NoteLayer，转发sync/dispose | Q102；便签层已实现但无人装配，仍限原两文件白名单，T1便签DOM验收不减少 |
| 2026-12-09 | 状态改为“冻结”，登记代码合并提交 `bbd4ab7` | `m1-canvas-assembly` 精确范围 slice、O.02 gates 和交叉评审 14/0/0 全部通过 |
