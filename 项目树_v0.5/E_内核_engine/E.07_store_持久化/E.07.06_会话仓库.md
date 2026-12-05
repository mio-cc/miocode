# E.07.06 会话仓库

| 项 | 内容 |
|---|---|
| 编号 | E.07.06 |
| 类型 | 实施 |
| 上级 | E.07 store 持久化 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `C.10` §2；`B.06.01`；`B.04.09`；`P.09` K403 |
| 最后修改 | 2026-12-05 |

## 1. 职责
按 `E.07-R6` 补上会话仓库：接口 `SessionRepo`、表 `hx_sessions`、迁移文件 `0002_sessions.sql`、SQLite 和 memstore 两种实现、契约测试。第 ⑦ 片的 `B.06.01`（会话管理）和 `B.04.09`（会话接口）是使用方。本叶子只管存取，不含业务规则（挂图时写系统消息、自动标题、默认授权书都在 `B.06.01`，后两项不在 M1）。

## 2. 不做什么
- 不做消息表 `hx_messages` 和会话与图的关联表 `hx_session_graphs`：M1 没有消息接口（`P.09` K260），会话挂的图直接存在 `Session.graph_ids` 里。两份草案留在 `E.07.02` §4.2，等 M4 的消息接口定稿。
- 不校验 `Session.mandates`（授权书是 M3），原样存取。
- 不写会话事件：走已有的 `Events().AppendSession`（`E.07.01` §4）。

## 3. 继承的上级约束
`E.07-R1`–`R6`、`E.07.01` §4、§5（游标、`ClampLimit`）、§7（`ErrNotFound`、`ErrConflict`）、`E.07.03` §4（迁移文件的写法）、`E.07.04`（写队列）、`C.10` §2（`Session` 的字段）。

## 4. 接口
```go
// engine/store/store.go：Store 加一个仓库
type Store interface {
    Graphs() GraphRepo
    Ops() OpRepo
    Runs() RunRepo
    Events() EventRepo
    Checkpoints() CheckpointRepo
    ToolCalls() ToolCallRepo
    Settings() SettingsRepo
    Sessions() SessionRepo                                   // 本叶子加
    Tx(ctx context.Context, fn func(Store) error) error
    Close() error
}

// SessionRepo 管会话（C.10 §2）。ID 和时间都由调用方传入（E.07-R5）。
type SessionRepo interface {
    Create(ctx context.Context, s gen.Session, at time.Time) (gen.Session, error)
    Get(ctx context.Context, id string) (gen.Session, error)
    List(ctx context.Context, q SessionQuery) (Page[gen.Session], error)
    Put(ctx context.Context, s gen.Session, at time.Time) error
    SoftDelete(ctx context.Context, id string, at time.Time) error
}
type SessionQuery struct{ Q string; Limit int; Cursor string }
```
- `Create`：`s.ID` 不能为空；`CreatedAt`、`UpdatedAt` 都写 `at`，`DeletedAt` 不写；ID 已存在（包括已软删除的）返回 `ErrConflict`。返回存进去的那一份。
- `Get`：不存在或已软删除：`ErrNotFound`。
- `List`：不含已删除的。置顶的在前，其余按 `updated_at` 倒序，同一时间按 `id` 倒序。`Q` 不是空串时只返回标题包含它的会话（按字面匹配、不分大小写；`Q` 里的百分号和下划线不当通配符）。`Limit` 经 `ClampLimit`；`Cursor` 用上一页的 `NextCursor`，对调用方不透明，无效时返回 `ErrBadCursor`。
- `Put`：整体覆盖这一行（`ID`、`CreatedAt` 不变），`UpdatedAt` 写 `at`，不动 `DeletedAt`；不存在或已软删除：`ErrNotFound`。"读—改—写"要放在 `Store.Tx` 里。没填的可选字段照原样存（读出来仍是空）；冗余列 `pinned` 在 `Pinned` 为空时写 0。
- `SoftDelete`：`DeletedAt`、`UpdatedAt` 都写 `at`；不存在：`ErrNotFound`；已经删除的：直接返回 nil。

## 5. 行为
- 表 `hx_sessions` 见 `E.07.02` §4.1；迁移文件 `migrations/0002_sessions.sql`（`E.07.03` §4 的写法：Up 段建表和索引，Down 段删表）。
- SQLite：全文在 `doc`（`gen.Session`）；`pinned`、`updated_at`、`deleted_at`、`title` 是为了排序和筛选冗余出来的列，写入时和全文一起更新（`E.07.02` §4.1 的约定）。标题筛选用 `instr(lower(title), lower(?)) > 0`；游标编码 `(pinned, updated_at, id)`。游标的编解码由 SQLite、memstore 两种实现各自私有（格式相同），不加进 `store.go` 的公共游标函数：公共的 `EncodeCursor` 放不下 `pinned`（`P.09` K405 ②）。
- memstore：同样的排序、筛选和游标规则；返回的是拷贝，调用方改了不影响存储（和其他仓库一致）。
- 读出时解码 `doc`，解码失败返回带会话 ID 的错误（同 `E.07.01` §7）。

## 6. 不变量
- 同一套契约测试在 SQLite 和 memstore 上都通过（`E.07-R3`）。
- `hx_migrations` 的最大序号是 2；从 `0001` 升级到 `0002` 不改动、不丢失已有的数据。

## 7. 错误处理
同 `E.07.01` §7：`ErrNotFound`、`ErrConflict`、`ErrBadCursor`。

## 8. 验收标准
1. 会话的增、查、列表（排序、筛选、分页）、改、软删除在两种实现上结果一致
2. 迁移：空库到 2；`0001` 的库升级到 2 后原有数据都在

### 实施卡
- 要建 / 要改的文件：`engine/store/store.go`、`engine/store/sqlite/sessions.go`、`engine/store/sqlite/sessions_test.go`、`engine/store/sqlite/sqlite_test.go`、`engine/store/sqlite/migrate_test.go`、`engine/store/sqlite/migrations/0002_sessions.sql`、`engine/store/memstore/memstore.go`、`engine/store/memstore/sessions.go`、`engine/store/storetest/storetest.go`、`engine/store/storetest/sessions.go`
- 说明：`engine/store/store.go` 只许加 `Sessions()`、`SessionRepo`、`SessionQuery`；`engine/store/memstore/memstore.go` 只许给 `data` 加 `sessions` 一项，`newData()` 和 `clone()` 各补这一项（`P.09` K405 ①）；`engine/store/sqlite/sqlite_test.go` 只许给 `wantSchema` 加 `hx_sessions` 一项、给 `E0702-T2` 加会话四个冗余列的对照；`engine/store/sqlite/migrate_test.go` 只许把 `E0703-T1` 的版本号改成迁移文件的最大序号、表清单加上 `hx_sessions`；`engine/store/storetest/storetest.go` 只许登记会话的用例。不许改 `0001_init.sql`。
- 不许碰的文件：`schema/`、`gen/`、`engine/store/sqlite/migrations/0001_init.sql`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例：
  - `E0706-T1 增改查`：`Create` 后 `Get` 得到存进去的那一份（`graph_ids`、`active_graph_id`、`entry_graph_id`、`orchestrator_model`、`orchestrator_effort`、`last_location` 都保真，没填的可选字段读出来仍是空）；`Put` 改标题、置顶、挂的图后 `Get` 一致，`UpdatedAt` 是传入的时间，`ID`、`CreatedAt` 不变
  - `E0706-T2 列表`：三个会话，一个置顶、标题各不相同、更新时间交错：置顶的排第一，其余按更新时间倒序；`Q` 按字面匹配标题（`Q` 里带百分号时不当通配符）；`Limit=2` 翻页不重不漏；已删除的不出现
  - `E0706-T3 软删除`：`SoftDelete` 后 `Get` 返回 `ErrNotFound`、`List` 里没有；再删一次返回 nil；`Put` 已删除的返回 `ErrNotFound`
  - `E0706-T4 不存在与重复`：`Get`、`Put`、`SoftDelete` 对不存在的 ID 返回 `ErrNotFound`；`Create` 重复 ID（包括已软删除的）返回 `ErrConflict`；`Create` 时 ID 为空返回错误
  - `E0706-T5 事务与游标`：同一个 `Tx` 里 `Create` 会话并用 `Events().AppendSession` 写两条事件，回调返回错误时两者都没有写入；`List` 的游标无效时返回 `ErrBadCursor`
  - `E0706-T6 迁移`：空库迁移后 `SchemaVersion` 是 2、`hx_sessions` 和它的索引都在；先用只有 `0001` 的迁移建库、写入一张图和一次运行，再加上 `0002` 迁移，图和运行都读得出来
- 允许使用的依赖：标准库、`modernc.org/sqlite`（测试，已登记）
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-05 | 新建：会话仓库（`E.07-R6` 说的 8 个仓库之一）。第 ⑦ 片开放前复查发现 M1 有 6 个会话接口，但没有任何叶子负责会话仓库 | `P.09` K403 |
| 2026-12-05 | 实施卡白名单加 `engine/store/memstore/memstore.go`（只许三处，见"说明"）；§5 写明游标的编解码由两种实现各自私有。接口、表、用例都不变 | `P.09` K405；沟通.md Q25（实施时发现） |
| 2026-12-05 | 状态改为"冻结"：第 ⑥d 片 `m1-session-store` squash 合并进代码仓库 `main`，提交 `4d1d86c961236c509abfa146ccbf2a0901e31189`（`G.02.06-R21`）；独立交叉评审 11 行（10 符合、1 有疑问已由 `P.09` K407 ③ 裁决） | `G.02.06-R21` |
