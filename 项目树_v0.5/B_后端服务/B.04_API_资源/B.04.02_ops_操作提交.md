# B.04.02 ops 操作提交

| 项 | 内容 |
|---|---|
| 编号 | B.04.02 |
| 类型 | 实施 |
| 上级 | B.04 API 资源 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | 引09 |
| 最后修改 | 2026-12-05 |

## 1. 职责
提交操作、撤销重做、撤回、分支与合并、提议的处理。这是**唯一能改图的接口组**（`B.04-R2`）。

## 2. 不做什么
- 不实现业务逻辑（调用内核或产品层）

## 3. 继承的上级约束
`B-R1`–`R4`、`B.03`、`B.04-R1`–`R4`。

## 4. 接口
| 方法 | 路径 | 说明 | 请求 → 响应 |
|---|---|---|---|
| POST | `/graphs/{id}/ops` | 提交一批 Op（`C.05.01` §4） | `{branch, base_version, group_id?, ops}` → 200 `Result` / 202 `{proposal_id}` / 409 |
| GET | `/graphs/{id}/ops?branch=&since_version=&actor=&cursor=` | 操作历史 | → `Page<OpRecord>` |
| POST | `/graphs/{id}/undo` | 撤销当前用户最近一组 | `{branch}` → `Result` |
| POST | `/graphs/{id}/redo` | 重做 | `{branch}` → `Result` |
| POST | `/graphs/{id}/ops/{op_id}/revert` | 撤回任意一条（含模型的） | → `Result` |
| POST | `/graphs/{id}/revert` | 回到某个版本 | `{branch, version}` → `Result` |
| GET | `/graphs/{id}/branches` | 分支列表（含落后 / 领先数） | → `Branch[]` |
| POST | `/graphs/{id}/branches` | 新建草稿分支 | `{name, from, at_version?}` → `Branch` |
| DELETE | `/graphs/{id}/branches/{name}` | 软删除分支 | → 204 |
| POST | `/graphs/{id}/branches/{name}/rebase` | rebase 到 main | → `Branch` |
| POST | `/graphs/{id}/branches/{name}/merge/preview` | 合并预览 | → `MergePreview` |
| POST | `/graphs/{id}/branches/{name}/merge` | 合并 | `{into, resolutions}` → `Result` |
| GET | `/graphs/{id}/proposals?status=open` | 提议列表 | → `Proposal[]` |
| GET | `/proposals/{pid}` | 提议详情 | → `Proposal` |
| GET | `/proposals/{pid}/preview` | 幽灵预览（`C.08` §4.3） | → `ProposalPreview` |
| POST | `/proposals/{pid}/decide` | 逐条处理 | `{accept, reject}` → `Result` |
| POST | `/proposals/{pid}/accept-all` · `/reject-all` | 全部采纳 / 拒绝 | → `Result` |
| POST | `/graphs/{id}/presence` | 上报正在编辑的节点（`B.05.04`） | `{scope, editing, cursor?}` → 204 |

## 5. 行为
- `actor` 一律来自鉴权（`Caller.Actor`），请求体里的 actor 字段被忽略（`C.05.01` §3）。
- `actor` 查询参数若提供必须是 `kind:id`，按 `kind` 和 `id` 精确匹配；裸 `id` 返回 `400 bad_request`。`instance_id` 不参与历史过滤。历史读取需要 `graph.read`（M1 固定放行）。
- 409 响应带 `missed_ops`，前端据此本地合并（`W.05`）。
- `cursor` 对调用方是不透明字符串；M1 实现可使用版本号的十进制字符串，但客户端不得解析或自行计算。
- 采纳提议：内部以用户身份把被采纳的 Op 提交给流水线，`approver=user`（`C.08-R7`）。
- `presence` 是 E 级事件，不落库，不经过 Op。

## 6. 不变量
- 响应结构与 OpenAPI 声明一致

## 7. 错误处理
按 `B.03.03` 映射。

## 8. 验收标准
1. 每个接口一个成功用例、一个失败用例（`B.04-R3`）

### 实施卡
- 要建 / 要改的文件：`internal/api/ops.go`、`internal/api/ops_test.go`
- 说明：`internal/api/routes.go` 只许追加本叶子的路由（`s.handle("METHOD /api/v1/…", s.handleXxx)` 一行一条）；`internal/api/server.go` 只许给 `Deps` 追加本叶子要用的依赖字段、在 `NewServer` 里补上它的缺省值和检查。已有的路由、字段和检查一个都不改（`P.09` K406 ②）

- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例（M1，`B.04.15` §4.1）：
  - `B0402-T1 提交 200/409/422/423`：M1 没有提议接口，不出现 202（`B.04.15` §4.1）
  - `B0402-T2 撤销只撤自己的`
  - `B0402-T3 revert 模型的修改`
  - `B0402-T6 伪造 actor 无效`
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - `B0402-T4 合并`（M2，分支与合并接口开放时；届时 `internal/api/branches.go` 进白名单）
  - `B0402-T5 提议逐条处理`（M4，提议接口开放时；届时 `internal/api/proposals.go` 进白名单；`B0402-T1` 那时补 202 的断言）
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-05 | 实施卡按 M1 接口清单（`B.04.15` §4.1，K260）整理：白名单去掉 `branches.go`、`proposals.go`；T4、T5 移入"在其他叶子跑的测试用例"（M2、M4）；`B0402-T1` 去掉 202（M1 没有提议接口）。编号不变，状态仍为草稿 | `P.09` K288 |
| 2026-12-05 | 实施卡白名单加 `internal/api/routes.go`、`internal/api/server.go`（只许追加本叶子的路由和依赖字段）。状态仍是草稿，随第 ⑦ 片开放改已审 | `P.09` K406 ② |
| 2026-12-08 | 状态改为“冻结”：M1-⑦ squash 合并进代码仓库 `main`，提交 `23d1ac6` | m1-api 片级门禁与交叉评审通过；`G.02.06-R21` |
