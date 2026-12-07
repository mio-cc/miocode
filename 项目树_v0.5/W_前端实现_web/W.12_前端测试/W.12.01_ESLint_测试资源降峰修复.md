# W.12.01 ESLint 测试资源降峰修复

| 项 | 内容 |
|---|---|
| 编号 | W.12.01 |
| 类型 | 实施 |
| 上级 | W.12 前端测试 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `W.12` §6.2、§6.4、§9；`W.10` §6.5、§10；`W.02.01`、`W.02.04`、`W.08.01` 的 ESLint 验收；`P.09` K440/Q81 |
| 最后修改 | 2026-12-07 |

## 1. 职责

降低前端测试在低内存开发机和整片门禁中的 ESLint 资源峰值。当前四个既有测试文件各自通过 ESLint Node API 加载完整配置，Vitest 默认文件并行时会同时启动多个 ESLint 实例，导致 `W0201`、`W0204-T8`、`W0801-T13`、`W10-T14` 出现超时。本叶只调整 Vitest 项目编排和测试文件环境归类，让这些测试在独立的串行资源组中运行。

## 2. 不做什么

- 不删除、跳过、拆弱或重写任何已有测试、样例、断言和测试编号。
- 不改变任何测试默认超时阈值；`W12-T13` 已有的 60 秒单条超时保持不变。
- 不改变 ESLint 规则、配置内容、生产代码、组件行为或产品契约。
- 不引入依赖，不修改 `tools/`、`schema/`、`gen/`、生成物或 `tools/relay/`。

## 3. 继承的上级约束

`W.12` §6.2、§6.4、§9；`W.10` §6.5、§10 第 2 条；`W.02.01` §7、`W.02.04` §7、`W.08.01` §10 第 6 条；`G.06.04`、`G.02.05-R30`、`G.02.06-R21`；`P.09` K440/Q81。

## 4. 接口与行为

- 保持现有 `jsdom` 与 `node` 项目的测试集合和测试环境语义。
- 新增一个 `lint-heavy` Vitest 项目，使用现有 `node` 环境和启动文件，`fileParallelism: false`，并设置独立的 `sequence.groupOrder`，让该组在普通测试项目之后运行。
- `lint-heavy` 项目只包含以下四个已有测试文件：
  - `src/routes/nav.test.ts`（W0201）
  - `src/shell/keys/registry.test.ts`（W0204-T8）
  - `src/components/ui/button/Button.test.tsx`（W0801-T13）
  - `src/lib/i18n/zh.test.ts`（W10-T14）
- 这四个文件从普通 `jsdom` 项目的 include/exclude 集合移入 `lint-heavy`；测试源码只在需要时补现有的 `// @vitest-environment jsdom` 标记，不能改变断言或测试编号。
- 普通 `jsdom`、既有 `node`、`lint-heavy` 三组共同运行时，所有测试文件仍各运行一次；时区脚本的两轮行为保持不变。

## 5. 验收标准

1. `pnpm -C web test` 在 `Asia/Shanghai` 和 `America/New_York` 两轮均通过；四个 ESLint 测试不再因并发资源峰值超时。
2. 四个既有测试文件中的所有断言和测试编号保持不变；`pnpm -C web run test:ids` 通过且没有重复或缺失编号。
3. `pnpm -C web lint`、`pnpm -C web build` 通过；生产构建产物无测试代码。
4. Vitest 普通项目与 `lint-heavy` 项目的 include/exclude 互斥且覆盖完整；同一测试文件不能在两个项目重复运行。
5. `go run ./tools/relay check W.12.01` ①–⑦ 通过；不调用网络或真实模型 API。

### 实施卡

- 要建 / 要改的文件：`web/vitest.config.ts`、`web/src/routes/nav.test.ts`、`web/src/shell/keys/registry.test.ts`、`web/src/components/ui/button/Button.test.tsx`、`web/src/lib/i18n/zh.test.ts`
- 说明：只调整测试项目 include/exclude、环境标记和资源编排；不要改变四个测试文件的断言、样例内容或测试编号。`web/vitest.config.ts` 可复用现有 `NODE_DIRS`，但新项目的 include 必须逐个写出四个文件，避免其他测试意外串行化。
- 不许碰的文件：`web/package.json`、`web/pnpm-lock.yaml`、`web/eslint.config.js`、`web/tests/`、`tools/`、`schema/`、`gen/`、`web/src/lib/protocol/`、其他 `web/src/` 文件、`tools/relay/`、`tools/build/`。
- 测试用例：无新增测试用例；复用四个既有 ESLint 测试和 W.12 的完整双时区门禁，另运行 `pnpm -C web run test:ids`、lint、build，并由评审者检查普通项目与 `lint-heavy` 项目的 include/exclude 互斥。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - `W0201-T1`–`T6`：`W.02.01`；本叶只改变其执行项目，不改变断言。
  - `W0204-T1`–`T8`：`W.02.04`；本叶只改变其执行项目，不改变断言。
  - `W0801-T1`–`T13`：`W.08.01`；本叶只改变其执行项目，不改变断言。
  - `W10-T1`–`T15`：`W.10`；本叶只改变其执行项目，不改变断言。
- 允许使用的依赖：现有 `vitest`、`jsdom`、Node 标准库；不新增依赖。
- 禁止事项：`G.02.05` 全部；尤其不得为通过门禁删除、跳过或放宽测试，不得改 ESLint 规则或生产代码。
- 完成标志：四个既有 ESLint 测试在双时区完整命令中通过，`test:ids`、lint、build 和本叶 relay check 全部通过，独立交叉评审通过。

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-07 | 新建 R21 质量修复叶：把四个会启动 ESLint 的测试文件移入串行 `lint-heavy` Vitest 项目，降低内存峰值，保持测试和断言不变 | `P.09` K440/Q81；m1-api 整片门禁的四个 ESLint 超时 |
| 2026-12-08 | 状态改为“冻结”：M1-⑦ squash 合并进代码仓库 `main`，提交 `23d1ac6` | m1-api 片级门禁与交叉评审通过；`G.02.06-R21` |
