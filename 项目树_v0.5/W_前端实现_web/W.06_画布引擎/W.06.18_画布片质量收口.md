# W.06.18 画布片质量收口

| 项 | 内容 |
|---|---|
| 编号 | W.06.18 |
| 类型 | 实施 |
| 上级 | W.06 画布引擎 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | G.06.03、G.06.04、G.02.06-R21、P.09 Q111 |
| 最后修改 | 2026-12-10 |

## 1. 职责
收口 M1-⑪c 画布片在既有 W.06.12/W.06.13 交付后暴露的静态质量门禁问题：只做明确列出的 CSS 令牌修正和 Prettier 格式修正，不改变画布行为、接口、测试断言、测试编号或生成物。该叶是片内质量修复叶，不能扩大已交付叶子的 `base/head` 范围。

## 2. 不做什么
- 不新增运行时行为、接口、依赖、文案或测试断言。
- 不修改 `schema/`、`gen/`、`*/generated/`、`tools/`、状态层、引擎共享类型或其他画布目录。
- 不删除、跳过、放宽或重命名既有测试；不把浏览器、视觉或性能验收改成单元验收。

## 3. 继承的上级约束
`G.02`、`G.02.05`、`G.02.06`、`G.06`、`G.06.03-R1`、`G.06.04`、`Q.01`、`W.06.12`、`W.06.13`、`P.09 Q111`。

## 4. 行为
- `web/src/canvas/core/nest/nest.css:32` 的 stylelint 报错只按 G.06.03-R1 改成对应设计令牌引用，保持计算后的视觉语义不变；不改其他样式规则。
- 对其余白名单文件只运行 Prettier 格式化；不得改变 AST 语义、导出接口、测试断言或测试编号。

## 5. 验收
1. 本叶 8 个 TypeScript 文件通过 Prettier 检查，`nest.css` 通过 Stylelint。
2. `pnpm -C web lint` 与 `pnpm -C web test` 在片级收口时通过，`pnpm -C web run test:ids` 无重复/缺失编号。
3. 格式修复不改变 AST 语义、导出、测试断言或测试编号；CSS 令牌替换保持视觉计算语义等价。
4. `go run ./tools/relay check W.06.18` ①–⑦通过；由片级 R23 流程对全片做最终验收。

### 实施卡
- 要建 / 要改的文件：`web/src/canvas/core/minimap/minimap.ts`、`web/src/canvas/core/minimap/minimap.test.ts`、`web/src/canvas/core/minimap/paint.ts`、`web/src/canvas/core/minimap/paint.test.ts`、`web/src/canvas/core/nest/card.ts`、`web/src/canvas/core/nest/card.test.ts`、`web/src/canvas/core/nest/index.ts`、`web/src/canvas/core/nest/transition.test.ts`、`web/src/canvas/core/nest/nest.css`
- 实施内容：TypeScript 文件仅运行 Prettier 格式化；`nest.css` 仅修复 `nest.css:32` 的 stylelint 令牌违规，使用与当前计算视觉效果等价的设计令牌。
- 不许碰的文件：上述文件以外的 `web/src/` 文件、`web/package.json`、`web/pnpm-lock.yaml`、`schema/`、`gen/`、`*/generated/`、`tools/relay/`、`tools/build/`。
- 测试用例：无新增测试用例；格式及令牌修复必须保持既有 Vitest 断言与编号完全不变。
- 允许使用的依赖：不新增依赖。
- 禁止事项：`G.02.05` 全部。
- 完成标志：逐项格式/Stylelint检查通过；片级 R23 lint、pnpm test、test:ids、relay slice、评审与 O.02 全部通过。

## 6. 交付
由另一方验证和评审。本叶只承担跨叶静态质量修复，不拥有 W.06.12/W.06.13 的既有行为，也不改变其已固定的 `base/head`；正式浏览器/视觉/性能验收仍分别由 W.12/W.11 持有。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-10 | 新建片内质量修复叶；明确收口 W.06.12/W.06.13 交付后暴露的格式和设计令牌门禁问题，不延长旧叶 `base/head` | P.09 Q111/K469；M1-⑪c 片级 `pnpm -C web lint` 阻塞 |
