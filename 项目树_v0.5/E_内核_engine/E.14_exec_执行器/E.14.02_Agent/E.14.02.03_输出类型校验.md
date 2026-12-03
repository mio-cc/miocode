# E.14.02.03 输出类型校验

| 项 | 内容 |
|---|---|
| 编号 | E.14.02.03 |
| 类型 | 实施 |
| 上级 | E.14.02 Agent |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | 引03 |
| 最后修改 | 2026-11-28 |

## 1. 职责
保证 Agent 的输出符合 `output_schema`：结构化输出策略、修复、带错误反馈重试，以及"找不到就说找不到"。

## 2. 不做什么
- 不实现解析和修复算法（`E.10.06`）

## 3. 继承的上级约束
`E.10.06`、`C.13.03-R3`。

## 4. 输出契约
`finishOutput(rc exec.RunCtx, client llm.Client, req llm.Req, first *llm.Resp, strategy structured.Strategy, spec llm.OutputSpec, typ string, validator structured.Validator, repairs, remaining int) (exec.Value, error)` 接手本轮已返回的响应；`remaining` 不含本轮。输出类型、wire schema 和非空 validator 必须来自同一冻结视图，不得退化成只检查 JSON 语法。

## 5. 校验与修复
- 用 `structured.Decode`；缺响应、length、filtered 或仍有工具调用不能作为最终值。仅 `format_invalid` 可走修复：追加 `structured.Feedback`，去掉业务工具后 `structured.Prepare` 请求，最多 `min(repairs, remaining)` 次，协议自身的 emit 不算业务工具。没有剩余轮数不再调用模型。
- 成功值带具体命名类型；按校验后 JSON 的字节数判断，≤8192 内联 `Data`（保留 JSON 数字），>8192 用 `rc.Blobs().Put` 保存原字节，仅返回 `Ref`。取消、模型或工作区错误原样或带 cause 传出；失败不发布部分结果，不在本叶做节点级重试或升级。

### 实施卡
- 要建 / 要改的文件：`engine/exec/agent/output.go`、`engine/exec/agent/output_test.go`
- 不许碰的文件：`engine/llm/structured/`、循环实现、运行层、`schema/`、`gen/`。
- 测试用例：
  - `E140203-T1 修正重试`：缺必填字段后修正；断言反馈含字段、无业务工具、原请求不变。
  - `E140203-T2 失败`：剩余零轮不调用、有一轮仍无效则 format_invalid；截断文本即使能解析也不得发布。
  - `E140203-T3 大输出转引用`：8192 字节内联，8193 字节只给引用且可读回原字节。
- 完成标志：先于工具循环独立跑通输出校验三例；依赖限 G.03.01 精确放行的 structured 包。
