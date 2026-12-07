# E.16.08 运行管理器关闭修复

| 项 | 内容 |
|---|---|
| 编号 | E.16.08 |
| 类型 | 实施 |
| 上级 | E.16 run 运行 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `E.16.01` §5、`E.16.07` §5、`B.01` §4；`P.09` K434 |
| 最后修改 | 2026-12-07 |

## 1. 职责

修复运行管理器关闭期间的并发边界：关闭开始后拒绝新的 `Start`，等待已经进入启动流程但尚未登记句柄的 Start 完成，再等待所有已登记运行的 `Done`。由 `Engine.Close` 调用 `Manager.Shutdown`，保证 Close 返回时不会遗漏在途启动或活动句柄。

## 2. 不做什么

- 不改运行调度判定、状态机、执行器协议、事件名、错误码或 `start.go` 的启动事务。
- 不增加新的公开错误码；关闭后的 Start 使用现有运行状态错误并保留错误链。
- 不修改已冻结的 E.16.01/E.16.07 生产接线行为；本叶只做管理器生命周期接缝和必要测试。

## 3. 继承的上级约束

`E.16-R1`–`R3`、`E.16.01` §5、`E.16.07` §5、`B.01` §4、`G.05.02`、`G.02.06-R21`。

## 4. 接口与行为

```go
// engine/run/manager.go
func (m *Manager) Shutdown(ctx context.Context) error
```

- `Shutdown` 原子地设置 closing 标志；之后进入 `Start` 的调用立即返回现有运行状态错误，不创建运行记录或 `run.created`。
- 已进入 `Start` 的调用计入在途计数；Shutdown 等计数归零后重新取活动句柄并等待其 Done，ctx 取消或超时原样返回。
- `Start` 完成启动事务、登记句柄或在任意错误返回路径都必须释放在途计数；closing 与 runs 表访问在同一把锁下协调。
- `Engine.Close` 先取消派发，再调用 `Runs().Shutdown`，之后刷新事件写入并关闭内核自有资源。

## 5. 验收标准

1. 阻塞执行器运行中调用 Shutdown，Shutdown 返回后执行器已被取消、Done 已关闭；持久化运行保持 `running`，供下次启动按 B.01 §4 恢复。
2. Shutdown 后 Start 被拒绝，不产生新的运行元数据和 `run.created`。
3. Start 与 Shutdown 并发时，Shutdown 等待在途 Start 完成并等待对应句柄；关闭后的持久化运行仍保持 `running`，不出现遗漏或数据竞争。
4. `go test -race` 在运行管理器包通过；不访问网络、不调用真实模型 API。

### 实施卡

- 要建 / 要改的文件：`engine/run/manager.go`、`engine/run/shutdown_test.go`、`engine/engine.go`
- 说明：`engine/engine.go` 只许把 Close 的运行等待段改为 `e.runs.Shutdown(ctx)`；`engine/run/manager.go` 只许增加 closing/在途计数、`Shutdown` 及 Start 的计数接缝；测试可在 `shutdown_test.go` 内注册阻塞执行器并包装 Store 事务制造并发窗口。`engine/run/start.go` 不改。
- 不许碰的文件：`schema/`、`gen/`、`engine/run/start.go`、`engine/run/loop.go`、`engine/run/control.go`、`engine/run/run.go`、`tools/relay/`、`tools/ci/`、`tools/build/`
- 测试用例：
  - `E1608-T1 Shutdown 等待在飞运行`：阻塞执行器保持运行活动；先停止派发后调用 Shutdown，断言执行器已取消、Done 已关闭且持久化运行保持 `running`，供下次启动恢复
  - `E1608-T2 Shutdown 拒绝新 Start`：无新运行记录、无 `run.created`，返回运行状态错误
  - `E1608-T3 Start 与 Shutdown 并发`：Start 卡在事务提交后/句柄登记前，Shutdown 等待其登记和退出；断言句柄 Done 已关闭且持久化运行保持 `running`；`-race` 无竞争
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - `E01-T6 关闭等在飞运行`：E.01.01 只登记调用关系，运行层修复片提供确定性实现
  - `B0600-T5` 的活动运行控制夹具：B.06.00 在本叶合并后把时序依赖改为阻塞执行器
- 允许使用的依赖：标准库、已有仓库依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`relay check` ①–⑦ 通过；修复片整体验证、独立评审通过

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-07 | 新建 R21 修复叶子：Manager.Shutdown、closing/在途 Start 边界和确定性阻塞执行器测试 | `P.09` K434；沟通.md Q65、Q66 |
| 2026-12-08 | 状态改为“冻结”：M1-⑦ squash 合并进代码仓库 `main`，提交 `23d1ac6` | m1-api 片级门禁与交叉评审通过；`G.02.06-R21` |
