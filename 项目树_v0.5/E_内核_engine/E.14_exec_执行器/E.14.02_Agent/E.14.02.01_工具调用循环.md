# E.14.02.01 工具调用循环

| 项 | 内容 |
|---|---|
| 编号 | E.14.02.01 |
| 类型 | 实施 |
| 上级 | E.14.02 Agent |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 引03 |
| 最后修改 | 2026-11-28 |

## 1. 职责
实现模型调用和工具调用的循环：渲染提示词 → 调模型 → 执行工具 → 把结果加回消息 → 再调模型，直到得到最终结果或达到上限。

## 2. 不做什么
- 不实现单个工具的逻辑（`E.11`）

## 3. 继承的上级约束
`E.14.02-R1`、INV-09、INV-14、`E.06.03`。

## 4. M1 运行接口
`agent.Executor.Run(rc exec.RunCtx, in exec.Inputs) (exec.Outputs, error)` 只接 ephemeral；参数在 Validate 和 Run 都检查。context、model 各一份且完整；role、prompt 有连线时覆盖参数，tools 可多连。`LoadPacket(rc, input)` 只认当前运行激活边交来的装配包，不从 `Value.Data` 反推污染、锁段或 Pointers。取模型须经 `rc.LLM(provider, model)`。

## 5. 从装配包到结果
1. `prompt.Render` 用冻结视图、注入的 Base 和 Counter；`OutputSchema` 给出与 `View.TypeSchema` 同一快照的输出契约。`RecordPrompt` 成功后才可请求模型；每次实际调用（含修复）由策略 client 记 `llm.call`，执行器不重复记账。
2. 只向模型声明已连接的受限工具；可信 `Packet.Pointers` 为真时按需补一次 `builtin:ws_read`。文本中的 `ws://`、伪造的端点名或 blob 存在本身均不授予读取权；引用必须在本运行 `Seen` 中。不支持必需工具的模型直接拒绝。
3. `max_turns` 含修复轮；`max_tool_calls` 按模型调用项扣，未知名或参数不符也耗预算，但只回错误说明，不调工具、不累计执行失败。成功绑定 `rc.Tool(id, opts)` 后以 `turn/index` 限定范围，调用 `Handle.Call`。支持并行时每批至多三项，按模型给的次序回填摘要、片段和原文引用，不回填完整原文；累积污染与继承约束。
4. 授权拒绝、取消立即结束；可反馈的执行错误由模型决定下一步，同一工具连续三次此类失败终止。次数用完撤下业务工具，提示模型直接收尾；模型轮数耗尽报 `structural`。终态交 `finishOutput`，只发布通过校验的 `result`。本片没有检查点、升级工具或 resident；原恢复、升级用例推后，不作本片门禁。

### 实施卡
- 要建 / 要改的文件：`engine/exec/agent/agent.go`、`engine/exec/agent/loop.go`、`engine/exec/agent/loop_test.go`
- 不许碰的文件：输出校验、内部摘要适配器、`engine/exec` 根契约、运行层、`schema/`、`gen/`。
- 测试用例：
  - `E140201-T1 工具循环`：脚本驱动模型、工具、终态；核对调用范围、消息顺序与污染。
  - `E140201-T2 调用上限`：工具预算耗尽停止执行并要求收尾；模型轮数单独封顶。
  - `E140201-T5 工具错误回传`：反馈可修正错误，重复执行失败有上限，拒权不降级成模型可重试的反馈。
  - `E1402-T5 指针读取`：可信指针包自动注入 ws_read，用本运行引用读取原文；无指针不自动注入，跨运行引用不得触达后端。
- 编号核对：分别对应 `TestE140201T1ToolLoop`、`TestE140201T2Budgets`、`TestE140201T5Failures`、`TestE1402T5RunPointer` 场景。验收还须让 relay 从测试源码读到带连字符的正式编号，不能只靠 Go 函数名。
- 完成标志：上述单节点用例在前一叶的输出校验基础上通过；正式事件与运行数据的发布不在本叶验收。
