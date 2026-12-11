# B.04.06 defs 节点库

| 项 | 内容 |
|---|---|
| 编号 | B.04.06 |
| 类型 | 实施 |
| 上级 | B.04 API 资源 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | 引09 |
| 最后修改 | 2026-12-11 |

## 1. 职责
提供节点库数据：节点类型、数据类型、类型兼容判断、配方、角色卡、子图库。

## 2. 不做什么
- 不实现业务逻辑（调用内核或产品层）
- M1 只开放 B.04.15 §4.1 的节点定义/类型/配方/角色卡列表与详情、类型兼容；node-presets、角色卡保存和子图库等待后续里程碑。

## 3. 继承的上级约束
`B-R1`–`R4`、`B.03`、`B.04-R1`–`R4`。

## 4. 接口
| 方法 | 路径 | 说明 | 请求 → 响应 |
|---|---|---|---|
| GET | `/nodedefs?category=&q=` | 节点类型目录（M1 为内置及已注册扩展；节点库条目分组待后续里程碑） | → `NodeDefItem[]` |
| GET | `/nodedefs/{ref}` | 完整定义及注册引用/包归属 | → `NodeDefItem` |
| GET | `/node-presets?q=&path=` | 节点库条目（所有包的 `node_presets`，含未启用包的、带原因，`C.15-R1`、`R3`）；不带参数时条目 ≤ 500 全部返回，超过时只返回第一层分类和总数；`path` 取某一类、`q` 搜索（`U.22-R10`） | → `{total, items: NodePresetItem[]}`（`NodePresetItem = {preset, package_id, package_name, source, enabled, disabled_reason?}`） |
| GET | `/types?layer=system\|business` · `/types/{ref}` | 类型列表、详情（字段、继承链、版本） | → `TypeItem[]` / `TypeItem` |
| POST | `/types/compat` | 两个类型能否连接 | `{src, dst}` → `Assign` |
| GET | `/recipes` · `/recipes/{ref}` | 配方 | → `RecipeItem[]` / `RecipeItem` |
| GET | `/rolecards` · `/rolecards/{ref}` | 角色卡（含继承解析后的结果） | → `RolecardItem[]` / `RolecardItem` |
| POST | `/rolecards` | 新建或保存新版本（保存前检查，`C.13.02` §4） | `RoleCard` → 201 |
| GET | `/library?q=` | 子图库：每项 `{name, version, versions[], description, ports {in[], out[]}, updated_at}`；`ports` 的每项 `PortSig {name, type, multi, role}`（`role` ∈ entry / exit / summary / escalation），由后端按该版本子图里的子图端口算出（`P.09` K145） | → `LibraryItem[]` |
| POST | `/library` | 把一个子图存入子图库（新版本） | `{graph_id, scope, name, version, description}` → 201 |
| GET | `/library/{name}/{version}` | 子图内容；`?as=graph` 时返回只读预览用的 `{graph, registry_hash, diags}`（把子图包成一张图，图 ID 由 `名@版本` 确定性派生，不落库，`W.09.02` §6.9） | → `Subgraph` / `GraphRead` |
| GET | `/library/{name}/{version}/ports` | 只取端口签名（画布上只有 `ref` 的子图引用节点用，`W.06.10`） | → `{in: PortSig[], out: PortSig[]}` |

## 5. 行为
- 节点库响应按注册表哈希做 ETag，前端缓存（`W.04.01`）。
- M1 前置为 E.03.05 → B.06.08 已合并；只调用 App.Defs，API 不直接 import engine/schema 或产品子包。category/q/layer 与继承、兼容逻辑由产品服务处理。
- 八个 GET 返回 B.04.15 已冻结的 NodeDefItem/TypeItem/RecipeItem/RolecardItem（或其数组），不退回 Summary 或裸定义。每次取服务同时返回的 Hash，以带双引号的 Hash 为 ETag；If-None-Match 含匹配实体标签或 * 时304且无正文，缺省/不匹配200。不要再另读 Live.Hash；详情引用可含 `/`，路由用末尾通配完整接收，保留 URL 解码语义。
- POST /types/compat 解码 gen.TypeCompatRequest，只传 src/dst 给产品服务，不扩出 src_node/dst_container。HTTP向量仅取冻结assign_vectors中不依赖上下文的案例；带来源/容器上下文的全量规则仍由 E.03.02 的既有全量测试验证，不能删改向量或旧测试。
- 存入子图库后，原位置的节点可以一键改成引用（前端提交 `set_subgraph_ref` Op）。
- 模型修改角色卡走 `res.edit_rolecard` 授权（编排者工具），不走这里的 HTTP。

## 6. 不变量
- 响应结构与 OpenAPI 声明一致

## 7. 错误处理
按 B.03.03 映射。defs.go 内将 app.IsCatalogNotFound 转为现有 notFoundError（带对应资源/ref），app.IsCatalogInvalid 转为现有 badRequestError/FieldError；不修改 errors.go 或错误码。解码/字段校验400，其他服务/继承/配置错误500。类型不可连本身是200 Assign{ok:false}，不是请求错误。

## 8. 验收标准
1. 每个接口一个成功用例、一个失败用例（`B.04-R3`）

### 实施卡
- 要建 / 要改的文件：`internal/api/defs.go`、`internal/api/defs_test.go`、`internal/api/routes.go`、`internal/api/server.go`
- 说明：`internal/api/routes.go` 只许追加本叶子的路由（`s.handle("METHOD /api/v1/…", s.handleXxx)` 一行一条）；`internal/api/server.go` 只许给 `Deps` 追加本叶子要用的依赖字段、在 `NewServer` 里补上它的缺省值和检查。已有的路由、字段和检查一个都不改（`P.09` K406 ②）

- 不许碰的文件：`schema/`、`gen/`、其他包的实现文件（只能 import 它们的导出接口）
- 测试用例（M1，`B.04.15` §4.1）：
  - `B0406-T1 节点库与 ETag`：四类列表/详情共八个GET分别有成功与服务失败；结构按B.04.15 schema校验，包归属/完整ref、节点筛选/类型layer、类型链/角色卡合并可见；详情缺失404、layer非法400、服务失败500；ETag取同次服务结果Hash，匹配/不匹配/标签列表/*、304无正文；ref含斜线可访问。
  - `B0406-T2 compat 与测试向量一致`：成功与失败HTTP映射、合法不兼容返回200；以公开安装的向量类型声明，对无src_node且无dst_container的assign_vectors逐项核对ok/rule/reason/expand/migrate；含真实上下文的全量向量保留既有E0302-T2。非法/未知类型和未绑定变量400，服务失败500。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：
  - `B0406-T3 角色卡保存检查`（M2，`POST /rolecards` 开放时）
  - `B0406-T4 子图库`（M2，`/library` 开放时；届时 `internal/api/library.go` 进白名单）
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-11 | 冻结：代码仓库 squash 合并 `fd88704`，正式交叉评审补录 `998b69f`（0 不符合 / 0 有疑问） | G.02.06-R21；父方 relay check EXIT=0 |
| 2026-12-09 | 固定M1九个接口、B.06.08前置、生成Item形状、ETag/错误与兼容上下文；顶格白名单完整登记routes/server | P.09 K461；修复旧记录与实际解析白名单不符，遵守冻结B.04.15结构 |
| 2026-11-23 | §4 新增 `GET /node-presets` | 第 8 棒写 `W.07.02`：`U.22-R10` 引用的接口没有登记；`P.09` K113 |
| 2026-11-23 | `/library` 返回 `ports`、`versions`、`updated_at`；`/library/{name}/{version}` 支持 `?as=graph`；新增 `…/ports` | 第 9 棒写 `W.09.02`（子图库与只有 `ref` 的子图引用的端口签名）；`P.09` K145 |
| 2026-12-05 | 实施卡白名单加 `internal/api/routes.go`、`internal/api/server.go`（只许追加本叶子的路由和依赖字段）。状态仍是草稿，随第 ⑦ 片开放改已审 | `P.09` K406 ② |
