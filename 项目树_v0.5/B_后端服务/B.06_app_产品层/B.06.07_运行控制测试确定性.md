# B.06.07 运行控制测试确定性

| 项 | 内容 |
|---|---|
| 编号 | B.06.07 |
| 类型 | 实施 |
| 上级 | B.06 app 产品层 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | B.06.00 B0600-T5、Q.01-R3/R4、G.05.04；K460 |
| 最后修改 | 2026-12-09 |

## 1. 职责

独立测试质量修复片 `m1-run-control-test`。修复 `internal/app/runs/runs_test.go` 中 B0600-T5 的活动运行夹具，业务实现、既有职责与接口保持原样。

孤立的 wait=timeout 汇合节点没有入边，被调度器立即判为就绪，执行器因无输入立即失败；虚拟时钟不推进并不能保持运行活动。原测试的 Pause/Resume/Cancel 与运行自行终结竞争，且 Pause/Resume 从 map 遍历取得，顺序不确定。该问题按 Q.01-R4 作为缺陷修复，不靠重试掩盖。

## 2. 边界

- 只改原测试文件；不改 RunService、App、Engine、执行器注册表、生产选项、内核或测试基础设施。
- 不重开 B.06.00 产品行为；本叶只替换测试夹具与确定控制顺序。
- 不删除、跳过、减少或放宽 B0600-T5 原有断言和超时；不调用真实模型、网络或外部文件。

## 3. 继承的上级约束

`B.06-R1`、`B.06.00` §4/§5 与实施卡 T5；`Q.01-R3`、`R4`；`G.05.04`；`G.02.06-R14`、`R17`；INV-08、INV-09。

## 4. 夹具与调用顺序

1. 使用已有 openApp 创建应用，在任何 Start 之前通过公开 `Engine.Registry().Install` 注册一个仅测试扩展 NodeDef，通过 `Engine.Executors()` 返回的注册表注册对应阻塞执行器。独立测试包名，例如 b0600-t5-fixture；不写 schema 文件、不覆盖内置节点、不添加生产接口。
2. 执行器首次进入时用 sync.Once 关闭 entered 通道，之后仅等待 `RunCtx.Done()` 才返回。测试在 Start 成功后通过 channel 同步等待 entered，超时仅作失败保护；不使用 time.Sleep 或快速完成的上游节点维持活动。
3. 原活动运行节点ID仍为ulid(900)，使用新的测试类型与空参数。图变量保留在原T5外层，供后面的Start校验、拒绝和列表测试继续使用。
4. 明确按 Pause→Resume→Cancel 顺序执行，保留各自成功、运行ID、最终cancelled及其他原断言。原 openApp 已在 Cleanup 中先取消活动运行并等Done、再关闭App/Store，继续复用，不以降低断言或改超时绕过清理。
5. 外层 `B0600-T5 RunService 行为与错误出口` 及 TestB0600T5 函数保留。在活动控制阶段嵌套 `B0607-T1 活动运行控制确定性` 子用例，避免复制整套流程执行两遍；其余查询和错误出口断言仍按原路径执行。

## 5. 必须保留的覆盖

Start缺省参数、冻结版本及持久化actor；控制成功、终态/无句柄错误；无效actor/graph_id/version/query；授权拒绝不建运行；列表过滤、K432空页游标及完整翻页；Get路径；Nodes序号/排序/scope/node_id交集；NodeDetail的输入输出、ctx/prompt引用、调用、状态时间错误、同执行费用和跨执行隔离；缺失资源、trace/control授权、损坏事件错误及Normalize错误链。现有断言均不得弱化。

## 6. 验收与实施卡

### 实施卡

- 要建 / 要改的文件：`internal/app/runs/runs_test.go`
- 说明：仅新增测试阻塞执行器/注册辅助函数、替换原活动运行夹具、用通道等待和有序控制调用、加入嵌套用例编号；不移动其他测试、不改生产代码。
- 不许碰的文件：`internal/app/runs/runs.go`、`internal/app/runs/control_internal_test.go`、`internal/app/app.go`、`internal/api/`、`engine/`、`schema/`、`gen/`、`tools/`、`go.mod`、`go.sum`
- 测试用例：
  - `B0607-T1 活动运行控制确定性`：原B0600-T5活动控制段中使用真实RunService与仅测试阻塞执行器；Start后等待entered，Pause→Resume→Cancel成功，Done关闭且持久化cancelled；原T5其他断言全部继续执行
- 必须通过：定向 `go test -race -count=20 -run TestB0600T5$ ./internal/app/runs`、该包全部测试、gofmt/vet/lint，以及 `go run ./tools/relay slice m1-run-control-test`
- 允许使用的依赖：标准库与已有仓库公开接口；不新增依赖
- 禁止事项：`G.02.05` 全部；不修改测试阈值、跳过不稳定用例或改工具让检查通过
- 完成标志：本叶用例、原B0600-T5全部覆盖、独立验证和交叉评审及适用门禁通过

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 新建并已审，独立片 m1-run-control-test | K460；API夹具审计确认产品层T5存在相同竞争，按测试文件归属单独修复 |
| 2026-12-09 | 状态改为“冻结”，登记代码合并提交 `9b837c3` | `m1-run-control-test` 通过精确范围slice、独立交叉评审14/0/0和O.02门禁 |
