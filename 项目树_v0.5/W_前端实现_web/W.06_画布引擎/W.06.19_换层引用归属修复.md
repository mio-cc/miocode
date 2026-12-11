# W.06.19 换层引用归属修复

| 项 | 内容 |
|---|---|
| 编号 | W.06.19 |
| 类型 | 实施 |
| 上级 | W.06 画布引擎 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | W.06 §4.3–§4.4、§6.4；W.06.06 §6.3、§7、§8、§10；W.06.17；`P.09` K471、K474 |
| 最后修改 | 2026-12-11 |

## 1. 职责
修复画布换层时渲染器引用与 DOM 池缓存的生命周期接缝。池在 `switchScope` 中摘下旧层元素并保留同一对象；渲染器只持有当前层引用，换层通知到达时必须静默清理当前层引用及其附属运行/编辑状态，随后由全量同步经池重新取回缓存对象。真正删除当前层元素仍由渲染器调用 `pool.release`，离开旧层时不得释放缓存对象。

## 2. 不做什么
| 不做 | 归谁 |
|---|---|
| 换层、换文档、DOM 元素 detach/attach、scrub/free 的池算法 | `W.06.01`、`W.06.06` |
| 引擎换层顺序、共享 EngineLife/Pool/Types 接口 | `W.06.01`、`W.06.06` |
| 节点、连线、便签内容渲染算法 | 本叶只补引用生命周期 |
| 产品状态、事件、契约、生成物与 relay 工具 | 其他叶或 O.01 |

## 3. 继承的上级约束
`W.06` §4.3–§4.4、§6.4；`W.06.06` §6.3、§7、§8；`G.06.02`、`G.06.03`；`G.02.05`、`G.02.06`；`P.09` K474。

## 4. 行为
1. `node.ts`、`edge.ts`、`note.ts` 分别订阅既有 `ctx.life.onScope`。回调只清空当前层的元素引用和附属缓存，不调用 `release`，不触碰池中已 detach 的 DOM。
2. 节点层清空 `els` 与 `runs`；连线层清空 `els`、`flows`、邻接表和 `dirty`；便签层清空 `els`、`shown`、`editing`，并移除编辑浮层。清理必须发生在池切换前已经发出的 scope 通知中。
3. 换层后的全量同步通过既有 `pool.node/edge/note(id)` 取回同一对象；当前层删除的 ID 才进入 `pool.release`，离开的旧层元素不产生 `not in current scope` 警告。
4. 每个订阅都由模块的 `dispose` 解除；模块销毁后再次触发 scope 事件不得访问 DOM 或缓存。

## 5. 数据结构
不新增公开接口、状态或全局单例；沿用 `NodeLayer`、`EdgeLayer`、`NoteLayer` 和 `EngineLife`。

## 6. 验收
1. root→X→root 往返后，父层节点、便签、连线元素引用与第一次相等，且没有 `pool.release(...): not in current scope` 警告。
2. 离开父层期间删除一个节点，返回后只有该节点被 release，其余元素引用保持不变。
3. 便签编辑中换层，编辑浮层与 editing 状态清除，返回后不提交旧编辑。
4. dispose 解除全部 scope 订阅，销毁后触发 scope 不产生副作用。

### 实施卡
- 要建 / 要改的文件：`web/src/canvas/core/render/node.ts`、`web/src/canvas/core/render/node.test.ts`、`web/src/canvas/core/render/edge.ts`、`web/src/canvas/core/render/edge.test.ts`、`web/src/canvas/core/render/note.ts`、`web/src/canvas/core/render/note.test.ts`
- 不许碰的文件：`web/src/canvas/core/engine.ts`、`web/src/canvas/core/render/pool.ts`、`web/src/canvas/core/types.ts`、`web/src/canvas/Canvas.tsx`、`web/src/state/`、`web/src/ops/`、`schema/`、`gen/`、`*/generated/`、`tools/`
- 函数签名：沿用现有渲染层工厂和 `EngineLife.onScope`；不新增公开接口。
- 测试用例：
  - `W0619-T1 换层引用复用`：root→X→root 后三类元素引用相等，且 release 警告为 0
  - `W0619-T2 换层期间删除`：父层离开期间删除一个节点，返回后只释放该节点，其余引用不变
  - `W0619-T3 编辑中换层`：便签编辑中换层清理编辑浮层与状态，返回后旧编辑不提交
  - `W0619-T4 销毁解除订阅`：dispose 后 scope 通知不访问元素、缓存或 DOM
- 允许使用的依赖：既有 TypeScript、Vitest、jsdom；不新增依赖。
- 禁止事项：`G.02.05` 全部；不调换 engine/pool 顺序；不通过放宽或删除原有断言掩盖 warning；不调用真实模型 API。
- 完成标志：W0619-T1–T4、局部 lint/test、`go run ./tools/relay check W.06.19` 通过；随后 W.06.17 在同片续做 T4–T8，⑪c 片级门禁统一执行。

## 7. 交付
由另一方验证和评审。按 `P.09` K475，本叶归入片 `m1-canvas-interact`，作为 W.06.17 的片内前置修复，用 `relay start W.06.19 --slice m1-canvas-interact --prereq-of W.06.17` 领取（需 O.01 R22 已合入 main）；W.06.17 不扩白名单，⑪c 片级门禁统一执行。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-11 | 新建修复叶，明确池负责 detach/attach 与 scrub/free，渲染器只清理当前层引用并在全量同步时重新取回缓存对象 | `P.09` K474；反馈 `2026-12-10_W.06.17_T4换层释放顺序.md` |
| 2026-12-11 | 片归属改为 `m1-canvas-interact`，以 `--prereq-of W.06.17` 片内前置修复领取；白名单与测试不变 | `P.09` K475 |
