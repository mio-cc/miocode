# B.04.16 图恢复 HTTP 接线修复

| 项 | 内容 |
|---|---|
| 编号 | B.04.16 |
| 类型 | 实施 |
| 上级 | B.04 API 资源 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `B.04.01` §4/§5、`B.06.00` §4/§5、`E.07.07`、`B.03.03`、`P.09` K438 |
| 最后修改 | 2026-12-07 |

## 1. 职责

补齐 M1 已定义的 `POST /graphs/{id}/restore` HTTP 适配。`E.07.07` 已提供存储恢复，`B.06.00` 已提供 `GraphService.Restore`；本叶只把 API 路由和 handler 接到产品层，并补真实 HTTP 验收，关闭 B.04.01 的 B0401-T6 恢复缺口。

## 2. 不做什么

- 不修改 `engine/store`、`engine/`、`internal/app/` 或 `schema/`。
- 不重新实现 `GraphRepo.Restore` 或 `GraphService.Restore`。
- 不改变错误码、响应结构、鉴权、删除语义或已冻结的 B.04.01 其他接口。
- 不修改 `tools/relay/`、`tools/build/`、`tools/ci/`。

## 3. 继承的上级约束

`B.04-R1`–`R5`、`B.04.01` §4–§8、`B.03.03`、`B.03.05`、`B.06.00` §4/§5、`E.07.07` §4、`G.02.06-R21`。

## 4. 接口与行为

```text
POST /api/v1/graphs/{id}/restore
成功：204 No Content，响应体为空
失败：沿现有 writeError 映射；图不存在为 404 not_found
```

- 路由按现有 `/graphs/{id}` API 的鉴权和 Origin 规则注册。
- handler 取 `id`，调用 `s.app.Graphs().Restore(ctx, id)`；成功只写 204。
- `GraphService.Restore` 的错误链由现有 `writeError` 处理；不存在图返回 404。
- 删除图后，GET 仍返回图元数据和文档（`E.07.01` §5 的 `Meta` 可读语义）；列表隐藏已删除图。
- 恢复后，GET 和列表重新返回该图；重复恢复仍返回 204。

## 5. 验收标准

1. `POST /graphs/{id}/restore` 成功返回 204 且无响应体。
2. 不存在图返回 404，错误码为 `not_found`。
3. 删除图后 GET 仍返回图元数据、列表隐藏该图；调用 restore 后读取和列表恢复；重复 restore 幂等 204。
4. 不改其他 Graph API 的现有成功/失败行为。

### 实施卡

- 要建 / 要改的文件：`internal/api/graphs.go`、`internal/api/graphs_test.go`、`internal/api/routes.go`
- 说明：`routes.go` 只许追加本叶子的 restore 路由；`graphs.go` 只许新增 restore handler 和更新本叶注释；`graphs_test.go` 只许新增本叶测试断言。`App.Graphs()`、`GraphService.Restore`、`GraphRepo.Restore` 和 E.07.07 的存储实现是只读前置。
- 不许碰的文件：`schema/`、`gen/`、`engine/`、`internal/app/`、`internal/api/server.go`、`tools/relay/`、`tools/ci/`、`tools/build/`
- 测试用例（用 `t.Run("B0416-Tn 名称", …)` 起名）：
  - `B0416-T1 restore 路由成功`：真实 memstore App + HTTP Server；新建图、删除后 GET 保留元数据且列表隐藏、POST restore 返回 204 且无响应体、读取和列表重新出现、重复 restore 仍 204。
  - `B0416-T2 restore 不存在图`：POST 不存在的图返回 404 `not_found`。
- 允许使用的依赖：标准库 + 已登记仓库依赖。
- 完成标志：`go run ./tools/relay check B.04.16` ①–⑦ 通过；独立验证和交叉评审通过。

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-07 | 新建 R21 修复叶：补 `POST /graphs/{id}/restore` 路由、handler 和真实 HTTP T6 断言；复用已交付的 GraphService/GraphRepo Restore | `P.09` K438；沟通.md Q79 |
| 2026-12-08 | 状态改为“冻结”：M1-⑦ squash 合并进代码仓库 `main`，提交 `23d1ac6` | m1-api 片级门禁与交叉评审通过；`G.02.06-R21` |
