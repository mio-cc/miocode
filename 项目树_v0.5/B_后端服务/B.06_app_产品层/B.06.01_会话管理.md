# B.06.01 会话管理

| 项 | 内容 |
|---|---|
| 编号 | B.06.01 |
| 类型 | 实施 |
| 上级 | B.06 app 产品层 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | 引15 |
| 最后修改 | 2026-12-05 |

## 1. 职责
管理会话：增删改查、挂图、当前图、会话事件。消息存储、自动标题随消息接口在 M4 做（`P.09` K403）。

## 2. 不做什么
- 不生成回复（`B.06.02`）
- M1 不存取消息、不挂默认授权书：消息接口和授权书分别到 M4、M3 才有（`P.09` K260、K403）

## 3. 继承的上级约束
`C.10`、`C.06.04`、`B.06-R1`–`R3`、`E.07.06`（会话仓库 `store.Sessions()`）。

## 4. 接口
```go
type Sessions interface {
    Create(ctx context.Context, title string) (*gen.Session, error)
    Get(ctx context.Context, id string) (*gen.Session, error)
    List(ctx context.Context, q SessionQuery) (store.Page[gen.Session], error)
    Update(ctx context.Context, id string, patch SessionPatch) (*gen.Session, error)
    Delete(ctx context.Context, id string) error                        // 软删除
    AttachGraph(ctx context.Context, id, graphID string, makeActive bool) error
    DetachGraph(ctx context.Context, id, graphID string) error
    Messages(ctx context.Context, id string, q MessageQuery) (store.Page[gen.Message], error)          // M4
    AppendUserMessage(ctx context.Context, id string, content string, sel *gen.Selection) (*gen.Message, error)   // M4
    AppendSystemMessage(ctx context.Context, id string, blocks []gen.MessageBlock) (*gen.Message, error)     // M4
}
```

## 5. 行为
- 标题：新会话标题为空时，第一条用户消息后自动生成（截取前 20 字；有模型时由对话 Agent 在回复结束后生成一个更短的标题，走 `B.06.02` 的同一条执行路径，不单独调用模型）。M4。
- 会话的存取用 `store.Sessions()`（`E.07.06`），经 `engine.Engine` 的公开方法拿到（`B.06-R1`）；"读—改—写"放在同一个 `Tx` 里。
- 每次修改都写会话事件（`session.updated`、`session.graph_attached` 等），seq 在同一事务分配。
- `DetachGraph` 取下当前图时先写 `session.graph_detached`；随后 `session.updated` 只报告其他会话字段，不用省略的 `active_graph_id` 表达清空。消费方收到当前图对应的 `session.graph_detached` 后把当前图置空。
- `AttachGraph(makeActive=true)` 时同时写一条带 `graph` 卡片块的 system 消息（例如"已创建图「竞品定价调研」"）。M4（随消息存储）。
- 会话默认授权书：新建会话时挂一份 1 档授权书（`S.04-R2`）。M3（随授权书）。

## 6. 不变量
- 删除会话不删除图
- 每次修改都有对应的会话事件

## 7. 错误处理
不存在：`ErrNotFound`。

## 8. 验收标准
1. 增删改与事件（M1）
2. 自动标题（M4）
3. 默认 1 档授权书（M3）
4. 删除不删图（M1）

### 实施卡
- 要建 / 要改的文件：`internal/app/session/*.go`、`internal/app/session/session_test.go`
- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）；不直接 import `engine/store` 的实现包，会话经 `engine.Engine` 的公开方法拿
- 测试用例：
  - `B0601-T1 增删改`：新建、读取、列表、改标题和置顶、挂图与取下图、切换当前图；取下当前图后当前图为空
  - `B0601-T2 事件`：每次修改都写对应的会话事件，和修改在同一个事务里；回调失败时都不写入
  - `B0601-T4 软删除`：删除后会话读不到、图还在
- 在其他叶子跑的测试用例（不算本叶子的完成条件，`P.09` K403）：
  - `B0601-T3 默认授权`（M3，`E.06` 实施授权书时）
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-05 | M1 范围收窄：只做会话的增删改、挂图取图、当前图和会话事件（存取用 `E.07.06` 的 `store.Sessions()`）；`B0601-T3 默认授权` 移入"在其他叶子跑的测试用例"（M3），消息和自动标题写明 M4；T1、T2、T4 的断言写具体。接口签名不变，状态仍是草稿，随第 ⑦ 片开放改已审 | `P.09` K403；第 ⑦ 片开放前复查 |
| 2026-12-08 | 状态改为“冻结”：M1-⑦ squash 合并进代码仓库 `main`，提交 `23d1ac6` | m1-api 片级门禁与交叉评审通过；`G.02.06-R21` |
