# B.06.09 会话产品服务补足

| 项 | 内容 |
|---|---|
| 编号 | B.06.09 |
| 类型 | 实施 |
| 上级 | B.06 app 产品层 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `B.06-R3`、`B.06.00`、`B.06.01`、`C.10`、`C.06.04`、`E.07.06`、`B.04.15`、`P.09` K461 |
| 最后修改 | 2026-12-09 |

## 1. 职责

补齐 `App.Sessions()` 产品层入口，并使 M1 会话更新服务完整支持 `gen.SessionUpdate` 的六个字段。

## 2. 不做什么

- 不改会话 schema、生成类型、事件 kind 或事件 data schema；消息服务仍在 M4 实现。
- 不改 `engine/store`、SQLite/memstore、迁移；会话仓库已将完整 `gen.Session` 存为 JSON。
- 不实现 HTTP 路由；`B.04.09` 负责把 `SessionUpdate` 映射到本服务。
- 不修改 `B.06.01` 冻结设计文档；本独立叶授权其既有产品代码的兼容增量，保留已有会话、挂图、取图和 M4 占位行为。

## 3. 继承的上级约束

`B.06-R1`–`R4`、`B.06.00`、`B.06.01`、`C.10`、`C.06.04`、`E.07.06`、`B.04.15`、`G.02.05`、`G.14`。

## 4. 接口

`internal/app/session/session.go` 持有业务逻辑，保留现有 `Sessions`、`SessionQuery = store.SessionQuery` 和 `New(e *engine.Engine, o Options) Sessions` 的签名。`Sessions.List` 仍返回 `store.Page[gen.Session]`，M4 消息方法仍留在该内部服务接口。

本文件扩展 `SessionPatch`，六个字段与 `gen.SessionUpdate` 一一对应，全部为指针，nil 表示不修改：

```go
type SessionPatch struct {
    Title              *string
    Pinned             *bool
    ActiveGraphID      *gen.Ulid
    OrchestratorModel  *string
    OrchestratorEffort *map[string]gen.Effort
    LastLocation       *gen.SessionUpdateLastLocation
}
```

新建 `internal/app/session/facade.go`，定义独立于存储类型的列表条件与适配器：

```go
type ListQuery struct {
    Q      string
    Limit  int
    Cursor string
}
type AppFacade struct { /* 持有 Sessions */ }
func NewAppFacade(s Sessions) *AppFacade
```

`AppFacade` 实现下列七个 M1 方法；除 List 转换分页形状外，全部转交底层 `Sessions`，不复制业务逻辑，不 import `internal/app`。

`internal/app/app.go` 定义面向 API 的接口、类型别名和出口：

```go
type SessionListQuery = session.ListQuery
type SessionPatch = session.SessionPatch

type SessionService interface {
    Create(ctx context.Context, title string) (*gen.Session, error)
    Get(ctx context.Context, id string) (*gen.Session, error)
    List(ctx context.Context, q SessionListQuery) (gen.SessionPage, error)
    Update(ctx context.Context, id string, patch SessionPatch) (*gen.Session, error)
    Delete(ctx context.Context, id string) error
    AttachGraph(ctx context.Context, id, graphID string, makeActive bool) error
    DetachGraph(ctx context.Context, id, graphID string) error
}
func (a *App) Sessions() SessionService
```

API 仅 import `internal/app` 及生成类型，不直接依赖 session 子包或存储。`AttachGraph` / `DetachGraph` 保留 error 返回；HTTP 需要完整 Session 时在操作成功后调用 Get。

## 5. 数据结构

持久化结构仍为 `gen.Session`，不新增持久化表或字段。必须显式转换生成类型之间的差异：`SessionUpdate.OrchestratorEffort` 的 `map[string]gen.Effort` 复制为 `Session.OrchestratorEffort` 的 `map[string]string`；`gen.SessionUpdateLastLocation` 复制为 `gen.SessionLastLocation`，逐字段复制 GraphID、Scope。不为消除类型差异修改生成物。

## 6. 行为

1. `App.Open` 使用已选时钟和 ULID 生成器创建 session manager，再用 `session.NewAppFacade` 组装并保存在 App；`App.Sessions()` 返回同一 M1 服务实例。app.go 只负责出口和组装。
2. Update 在现有 `m.tx` 的同一个 `Store.Tx` 闭包内读取会话、验证整个 patch、应用所有非 nil 字段、更新时间、写回完整 Session 并追加一次 `session.updated`。不在事务外预读后整项覆盖。memstore 的事务锁及 SQLite 的单 writer 已串行执行读改写；不另加服务锁。Update 与 AttachGraph、DetachGraph 交错完成后应同时保留已提交的元数据和图归属。
3. 空 patch 拒绝；title 允许空串，pinned=false 是显式更新。不得对 PATCH 调用 `gen.SessionUpdate.ApplyDefaults()`，不得把未发送的 pinned 改成 false。非 nil active_graph_id 必须属于会话现有 graph_ids；清除当前图仍通过 DetachGraph，不经 PATCH 偷挂图。
4. orchestrator_model 空串清除临时覆盖（Session 对应指针置 nil）；非空模型引用及 orchestrator_effort 的每个键均按第一个 `/` 拆为非空 provider 与 model，model 可继续含 `/`。只校验引用写法，不访问提供方或联网发现模型。effort 值只允许 `off`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max`。
5. orchestrator_effort 与 last_location 整体替换；空 effort 表清空旧条目，last_location 未出现的可选子字段不从旧值合并。复制输入的 map 和指针内容，调用方后续修改不得影响返回或持久化值。
6. `session.updated` data 只用冻结契约已有的 title、pinned、active_graph_id、updated_at。只改 model/effort/last_location 时发合法 `{updated_at}`；混合 patch 可附本次变更中契约允许的字段。省略字段是元数据失效通知，不表示清除或还原。一次成功 Update 仅追加一条事件。
7. 任何校验、写入、AppendSession 失败都回滚全部字段；事务成功提交后才按既有 obs.Hub 路径广播。返回完整更新后的 Session，完整 Get 是后续全部元数据的权威值。
8. facade.List 把 ListQuery 转成 SessionQuery，再将 store.Page 转成 gen.SessionPage；Items 没有条目时返回空数组，NextCursor 为空时生成字段置 nil，有下一页时复制为非 nil 指针。Q/Limit/Cursor 和既有排序、软删除规则均保留。

## 7. 不变量

- 六字段能分别和组合更新；未发送字段不变，事务失败不留下部分更新。
- 一个 Update 事务只写一条合法 session.updated，提交后才广播。
- session.updated 是六字段元数据失效通知，完整 Session 由 Get 获取。
- API 通过 App.Sessions 使用 M1 接口，不获得 store.Page 或 M4 方法。

## 8. 错误处理

- `session.go` 保留既有 `ErrNotFound = store.ErrNotFound` 兼容链，新增独立哨兵 `ErrSessionNotFound`。Get、Update、Delete、AttachGraph、DetachGraph 在读取目标会话遇到 store.ErrNotFound 时，返回同时包装这两个错误的错误，既有 errors.Is(err, session.ErrNotFound) 继续成立。图 Meta 缺失错误不包装成会话缺失。
- `session.go` 新增 `ErrInvalid`；当前图未挂载、模型引用格式无效、effort 键/值无效或空 patch 均包装该错误，Session 与事件不变。
- `app.go` 导出 `ErrSessionNotFound = session.ErrSessionNotFound`、`ErrSessionInvalid = session.ErrInvalid` 及 `IsSessionNotFound(err error) bool`、`IsSessionInvalid(err error) bool`，均用 errors.Is。API 先判会话错误，再判通用图错误；HTTP 映射由 B.04.09 负责。
- 存储或 AppendSession 失败带上下文返回，回滚且不广播；不得把其他存储错误归为参数错误。

## 9. 性能与资源

沿用一次事务内读取、写回和事件追加；不增加网络模型发现、模型调用或后台 goroutine。

## 10. 验收标准

1. App.Sessions 可提供七个 M1 方法，List 使用 gen.SessionPage；App 生命周期统一持有服务。
2. 六字段分别和组合更新后返回与重读一致，nil 不改、空值清除及整体替换正确。
3. 未挂当前图、非法模型引用、非法 effort 键/值和空 patch 拒绝，原 Session 与事件不变。
4. AppendSession 失败时六字段整体回滚且不广播；成功时只追加一条契约合法事件，提交后广播。
5. 并发元数据更新和挂图/取图不丢彼此提交的字段；旧会话错误链与新具名错误均可判定。
6. 仅用 memstore、虚拟时钟和 fake，不调用真实模型 API。

### 实施卡

- 要建 / 要改的文件：`internal/app/app.go`、`internal/app/app_test.go`、`internal/app/session/session.go`、`internal/app/session/facade.go`、`internal/app/session/session_test.go`。
- 不许碰的文件：`schema/`、`gen/`、`engine/store/`、`engine/obs/`、`internal/api/`、`web/`、其他包的实现文件；不修改 B.06.01 设计文档，产品代码兼容增量由本独立叶授权。
- 函数签名：以本叶 §4、§8 为准；App.Sessions 的公开接口定义在 app.go，业务和分页适配在 session 子包。
- 测试用例：
  - `B0609-T1 六字段更新与完整读取`：六字段逐项及组合更新、nil 不改、pinned=false、model 空串清除、effort/位置整体替换、输入副本隔离，返回与重读一致。
  - `B0609-T2 图归属和模型引用校验`：未挂当前图、非法模型 ref、非法 effort 键/值、空 patch 拒绝；ref 的 model 部分可含斜线；Session 和事件不变。
  - `B0609-T3 事务事件与回滚`：成功只追加一条事件且提交后广播，追加失败六字段整体回滚；用受控并发验证 Update 与挂图/取图均保留提交结果，不用 sleep 猜执行顺序。
  - `B0609-T4 事件字段兼容`：分别单改 model/effort/last_location 只发 timestamp-only 事件，混合更新只含 schema 已定义字段；事件用冻结 schema 校验。
  - `B0609-T5 App facade`：App.Sessions 完成 create/get/list/update/delete 与 attach/detach；覆盖 Q/Limit/Cursor、空列表和 next_cursor 映射；会话缺失同时保留旧链和新具名判断，图缺失不误判为会话缺失。
- 允许使用的依赖：标准库、仓库已有依赖及 engine/gen 公开接口；不新增依赖。
- 禁止事项：G.02.05 全部；不得改变事件契约、放松既有测试或调用真实模型 API。
- 完成标志：G.14 全部条件；`go run ./tools/relay check B.06.09` 全部通过。

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 新建已审叶，固定 M1 facade/分页、六字段部分更新、事务与错误出口及五项验收 | P.09 K461；API 前置能力缺口与代码只读核对 |
| 2026-12-09 | 状态改为冻结，登记代码合并提交 `67de0b8` | `m1-session-service` 精确范围O.02/relay slice通过；交叉评审18/0/0（a8b4de7、7bd4c90）；按G.02.06-R21 |
