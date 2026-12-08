# E.07.07 图恢复存储修复

| 项 | 内容 |
|---|---|
| 编号 | E.07.07 |
| 类型 | 实施 |
| 上级 | E.07 store 持久化 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `E.07.01` §4、`E.07.02` §4.1、`E.07.05` §5；`B.04.01` §4；`P.09` K434 |
| 最后修改 | 2026-12-07 |

## 1. 职责

补齐 M1 图软删除后的恢复能力。`GraphRepo.Restore` 只清除目标图的 `deleted_at`，不修改图文档、版本、分支或运行记录；memstore 与 SQLite 行为一致，并由同一条契约用例验证。

## 2. 不做什么

- 不改变 GraphRepo 之外的 Store 接口。
- 不新增迁移、表、字段、生成类型或 API 路由。
- 不在本叶实现产品层 `GraphService.Restore`；HTTP 适配由 B.06.00/B.04.01 在本修复合并后接线。

## 3. 继承的上级约束

`E.07-R1`–`R6`、`E.07.01` §4、`E.07.01` §8、`E.07.02` §5、`E.07.05` §5、`E.07-R3`、`G.02.06-R21`。

## 4. 接口与行为

```go
// engine/store/store.go
 type GraphRepo interface {
     // …已有方法…
     Restore(ctx context.Context, id string) error
 }
```

- `Restore` 在事务内把目标图的 `deleted_at` 清空；图不存在返回 `store.ErrNotFound`。
- 已恢复的图再次恢复是成功的幂等操作。
- 恢复不改 `updated_at`、全文、版本、Op、分支或图 ID。
- 列表在恢复后重新返回该图；读取和后续提交路径保持原有行为。

## 5. 验收标准

1. memstore 与 SQLite 都能恢复已软删除图。
2. 不存在图返回 `ErrNotFound`，重复恢复成功。
3. 契约测试覆盖恢复前列表隐藏、恢复后列表出现、元数据与版本不变。

### 实施卡

- 要建 / 要改的文件：`engine/store/store.go`、`engine/store/storetest/storetest.go`、`engine/store/storetest/graphs.go`、`engine/store/memstore/graphs.go`、`engine/store/memstore/memstore_test.go`、`engine/store/sqlite/graphs.go`、`engine/store/sqlite/sqlite_test.go`
- 不许碰的文件：`schema/`、`gen/`、`engine/store/sqlite/migrations/`、`tools/relay/`、`tools/ci/`、`tools/build/`、`internal/api/`、`internal/app/`
- 测试用例：
  - `E0707-T1 恢复契约`：memstore 与 SQLite 共享同一契约测试，软删除后列表隐藏，Restore 后列表出现，元数据和版本不变
  - `E0707-T2 不存在与幂等`：不存在图返回 `ErrNotFound`；同一图重复 Restore 成功
- 允许使用的依赖：标准库、`gen`、已登记的 SQLite 依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`relay check` ①–⑦ 通过；修复片整体验证、独立评审通过

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-08 | 状态改为“冻结”：修复片 `m1-store-restore` squash 合并进代码仓库 `main`，提交 `eeb5ceb`（`G.02.06-R21`） | 片级 relay 验证、独立评审和合并前 gates 全部通过；E0707-T1/T2、memstore/SQLite 恢复实现和共享契约测试完成 |
