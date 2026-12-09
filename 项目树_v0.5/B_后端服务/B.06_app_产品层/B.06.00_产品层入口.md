# B.06.00 产品层入口

| 项 | 内容 |
|---|---|
| 编号 | B.06.00 |
| 类型 | 实施 |
| 上级 | B.06 app 产品层 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | `B.06-R3`、`B.06-R4`；`E.01.01`；`B.01` §3；`P.09` K411、K464-R21 |
| 最后修改 | 2026-12-10 |

## 1. 职责
把内核交给接口层：建好 `engine.Engine`（`E.01.01`），把内置资产嵌进程序，并提供 `App`——接口层（`internal/api`）唯一可以依赖的产品层入口。

## 2. 不做什么
- 不含业务逻辑：会话管理在 `B.06.01`，图服务在本次 K426 修复范围内（供 `B.04.01` 等接口叶子使用），设置在 `B.06.03`，其余在各自的叶子。
- 不读配置文件、不开数据目录（`cmd/anydoor` 做好了传进来，`B.02`）。

## 3. 继承的上级约束
`B.06-R1`–`R4`、`B.01` §2（`internal/app` 不 import `internal/api`、`internal/sse`）、`E.03-R4`、`S.03-R3`。

## 4. 接口
```go
// internal/app/assets/assets.go
package assets

import (
    "embed"
    "io/fs"
)

//go:embed all:schema
var embedded embed.FS

// FS 的根是仓库的 schema/ 目录；复制进本包的 schema/ 资产由构建前的资产同步步骤生成。
var FS = mustSchemaFS()

func mustSchemaFS() fs.FS {
    f, err := fs.Sub(embedded, "schema")
    if err != nil {
        panic(err)
    }
    return f
}

// internal/app/app.go
package app

// Options 是 cmd/anydoor 准备好的东西（B.02 §5）。
type Options struct {
    Store    store.Store      // 已打开、已迁移
    Blobs    blob.Store
    Clock    sched.Clock      // nil：sched.RealClock
    Secrets  engine.SecretResolver  // 平台层的 secret.Store
    Models   engine.ModelConfig      // 提供方配置、演示模式
    Pools    sched.Config
    Instance string
    Logger   *slog.Logger
}

// App 是产品层给接口层的入口；方法随各产品叶子交付逐个加。
type App struct{ /* 私有 */ }

func Open(ctx context.Context, o Options) (*App, error)   // 组装内核，失败返回错误
func (a *App) Engine() *engine.Engine
func (a *App) Assets() fs.FS
func (a *App) Close(ctx context.Context) error

// 图服务错误和接口，供 internal/api 使用；接口层不依赖 engine 子包。
var ErrNotFound, ErrConflict, ErrInvalidGraph error

type GraphService interface {
    List(ctx context.Context, q GraphListQuery) (GraphPage, error)
    Create(ctx context.Context, req GraphCreate) (GraphRead, error)
    Get(ctx context.Context, id, branch string, version int64) (GraphRead, error)
    PatchTitle(ctx context.Context, id, branch string, req GraphMetaUpdate) (OpsApplied, error)
    Delete(ctx context.Context, id string, at time.Time) error
    Restore(ctx context.Context, id string) error
    Validate(ctx context.Context, id, branch string) (GraphValidation, error)
}
func (a *App) Graphs() GraphService

// OpsService 是接口层的 Op 入口；请求和响应只用 gen 结构，避免 internal/api 依赖 engine/op。
type HistoryQuery struct {
    Branch, Actor, Cursor string
    SinceVersion, Limit int64
}
type OpsService interface {
    Submit(ctx context.Context, graphID string, actor gen.Actor, req gen.OpsRequest) (gen.OpsApplied, error)
    History(ctx context.Context, graphID string, actor gen.Actor, query HistoryQuery) (gen.OpRecordPage, error)
    Undo(ctx context.Context, graphID string, actor gen.Actor, req gen.UndoRequest) (gen.OpsApplied, error)
    Redo(ctx context.Context, graphID string, actor gen.Actor, req gen.UndoRequest) (gen.OpsApplied, error)
    RevertOp(ctx context.Context, graphID, opID string, actor gen.Actor, reason string) (gen.OpsApplied, error)
}
func (a *App) Ops() OpsService

var ErrNodeLocked, ErrEstopped, ErrForbidden, ErrBadRequest error
func IsNodeLocked(error) bool
func IsEstopped(error) bool
func IsForbidden(error) bool
func IsBadRequest(error) bool

// RunService 是运行接口的产品层入口，API 不直接依赖 engine/run。
type RunService interface {
    Start(ctx context.Context, actor gen.Actor, req gen.RunStart) (gen.RunStarted, error)
    List(ctx context.Context, actor gen.Actor, query RunQuery) (gen.RunMetaPage, error)
    Get(ctx context.Context, actor gen.Actor, id string) (gen.RunView, error)
    Pause(ctx context.Context, actor gen.Actor, id string) (gen.RunMeta, error)
    Resume(ctx context.Context, actor gen.Actor, id string) (gen.RunMeta, error)
    Cancel(ctx context.Context, actor gen.Actor, id string) (gen.RunMeta, error)
    Nodes(ctx context.Context, actor gen.Actor, id string, query NodeQuery) (gen.NodeSnapshot, error)
    NodeDetail(ctx context.Context, actor gen.Actor, id, execKey string) (gen.NodeDetail, error)
}
func (a *App) Runs() RunService

type RunQuery struct {
    GraphID, SessionID, Status, Cursor string
    Limit int
}
type NodeQuery struct {
    Scope, NodeID string
}

var ErrRunNotFound, ErrRunState, ErrRunUnsupported, ErrRunInvalid error
func IsRunNotFound(error) bool
func IsRunState(error) bool
func IsRunUnsupported(error) bool
func IsRunInvalid(error) bool
```

## 5. 行为
1. `Open` 是 M1 唯一的内核组装入口，每次成功调用只创建一个 `engine.Engine`，并将其所有权封装在返回的唯一 `App` 中；cmd 只调用一次 `app.Open`，不得另行调用 `engine.New`。`Open` 调 `engine.New(engine.Deps{Store, Blobs, Clock, Secrets, Assets: assets.FS, Models, Pools, Instance, Logger})`；内核组装失败原样返回错误。`App.Close(ctx)` 将该 App 所属 Engine 的关闭委托给 `Engine.Close(ctx)`。
2. `internal/app/assets/schema/` 是构建前从仓库 `schema/` 同步的嵌入副本：包含根下全部 `*.schema.json` 和 `builtin/`（不含 `examples/`）。`assets.FS` 用 `fs.Sub` 把 `schema/` 子目录作为根交给内核；`assets_test.go` 逐项核对副本和仓库源一致，并确认没有 `examples/`。同步步骤不得修改源 `schema/` 或生成 `gen/`。嵌入在编译时完成，和 `schema/builtin/messages` 的嵌入互不相干。
3. 演示模式（`--fake-llm`）由 `engine.ModelConfig.Demo` 表达，本叶子不做别的处理。
4. **RunService（K431）**：`App.Runs()` 返回本产品层的完整 M1 运行服务；`internal/api` 只调用该服务，不直接依赖 `engine/run`。
   - `Start` 将 `gen.RunStart` 映射为 `run.StartRequest`：branch 缺省 `main`、version 缺省最新、inputs 缺省空对象、session_id 原样传递；M1 的 `gen.RunStart` 没有 budget 字段，不新增字段；actor 由调用方显式传入。成功返回实际 `run_id`、冻结的 `graph_version` 和初始 status。`run.start` 拒绝归一为 `ErrForbidden`；冻结预检拒绝归一为 `ErrRunUnsupported`，图校验失败归一为 `ErrRunInvalid`，均保留原错误链。
   - `List`、`Get` 对每个返回的运行按 `run.read` 判定；列表支持 `graph_id`、`session_id`、`status`、不透明 cursor 和 limit 过滤/分页，只返回该 actor 可读的运行。分页先按 `E.07.01` 的 RunRepo 取原始页，再过滤不可读项；允许短页或空页仍带 `next_cursor`，游标原样取原始页、不按过滤后最后一项重算。调用方以缺少 `next_cursor` 为结束，连续翻页不得重复、漏掉可读项或游标不推进（K432）。`Get` 返回持久化 `RunMeta`；`current_path` 按节点状态投影里 `running` / `waiting` 的 `Loc` 生成并按 `exec_key` 排序，M1 的 `pending_approvals` 恒为 0。
   - `Nodes`、`NodeDetail` 按 `trace.read` 判定。`Nodes` 返回同一运行当前持久化的节点状态投影，`seq = RunMeta.LastSeq`；`scope` 是 `Loc.Path` 的路径前缀（只匹配完整路径段），`node_id` 是精确 ULID 过滤，两者同时传入时取交集；items 按 `exec_key` 排序，空结果为 `[]`。`NodeDetail` 必须用完整 `exec_key` 精确定位同一运行的一次节点执行，再按 `C.06.05-R5` 的 `obs.ExecKey(event.Loc)` 等于目标完整键筛选同运行事件（不把可变显示路径作为执行身份），组装输入/输出引用、最近一次 `prompt.rendered.ref`、全部 `llm.call` / `tool.call`、上下文输入 `context` 的 `ctx_ref`、状态/错误和起止时间；`cost_micros` 是筛选后每条 `llm.call.cost_micros` 的和，没有调用时为 0，不与 `NodeStateRow.CostMicros` 再次相加（K432）。缺失运行返回 `ErrRunNotFound`，不存在的执行键也返回 `ErrRunNotFound`。只返回引用、不读取 blob 正文；读取内容仍须由运行工作区的引用权限控制。
   - `Pause`、`Resume` 用 `run.pause` 判定，`Cancel` 用 `run.cancel` 判定；actor 显式传给内核。只控制当前进程中仍有活动句柄的运行；持久化运行不存在活动句柄或已终态时返回 `ErrRunState`，不声称已恢复运行。成功后返回最新持久化 `RunMeta`。授权拒绝统一归一为 `ErrForbidden`；不存在统一归一为 `ErrRunNotFound`；不允许的状态/已退出控制统一归一为 `ErrRunState`。
   - 运行查询、节点投影和详情都只读 `Store` / `Events` / `Blobs` 的公开接口；不得绕过事件日志或直接修改运行状态。actor 缺失或字段无效返回 `ErrBadRequest`。列表、投影、详情中的事件解码错误原样返回并带上下文，不跳过损坏记录。

## 6. 不变量
- `internal/app` 不 import `internal/api`、`internal/sse`（`B.01` §2，`tools/depcheck` 检查）
- 程序运行时不依赖仓库目录：内置资产全部来自嵌入

## 7. 错误处理
内核组装失败：返回带原因的错误，不留下半初始化的 `App`。RunService 按 §5 归一授权拒绝、资源不存在、状态冲突、不支持的节点、图校验失败和无效查询；保留底层错误链，事件/存储解码错误带上下文返回，不静默跳过。

## 8. 验收标准
1. 用 `memstore`、内存 blob、假密钥解析器打开 `App`，内核注册表里有 13 个内置节点定义
2. 嵌入的资产里有全部 `*.schema.json` 和 `builtin/` 的四个目录，没有 `examples/`

### 实施卡
- 要建 / 要改的文件：`internal/app/app.go`、`internal/app/app_test.go`、`internal/app/assets/assets.go`、`internal/app/assets/assets_test.go`、`internal/app/assets/schema/`、`internal/app/graph/`、`internal/app/ops/`、`internal/app/runs/`、`internal/app/runs/runs.go`、`internal/app/runs/runs_test.go`
- 不许碰的文件：`schema/`、`gen/`、`engine/`、`internal/api/`、`internal/sse/`、其他包的实现文件
- 测试用例：
  - `B0600-T1 打开与资产`：`Open` 成功；`Engine().Registry().Snapshot()` 里有 13 个内置节点定义；`Assets()` 能读到每个 `*.schema.json`，读不到 `examples/` 下的任何文件，并逐项确认 `internal/app/assets/schema/` 与仓库 `schema/` 源一致
  - `B0600-T2 内核组装失败`：`Options` 缺必填项（如 `Instance` 为空）时 `Open` 返回错误，错误里写明缺的是哪一项
  - `B0600-T3 图服务错误出口`：图服务把存储/Op 错误归一为 `ErrNotFound`、`ErrConflict`、`ErrInvalidGraph`，`errors.Is` 可判断；列表、读取、改标题、校验的成功路径由 B.04.01 调用；恢复路径由 `GraphService.Restore` 调用 `GraphRepo.Restore`，不存在图归一为 `ErrNotFound`，具体 HTTP 路由由 B.04.01 验收
  - `B0600-T4 Op 服务错误出口`：OpsService 把 Op 错误归一为 `ErrNodeLocked`、`ErrEstopped`、`ErrForbidden`、`ErrBadRequest`，`Is*` 可判断；无可撤销归一为成功空 applied
  - `B0600-T5 RunService 行为与错误出口`：用 memstore、内存 blob、固定时钟和假图/假事件运行完整服务；验证 Start 的默认值与返回、List 过滤分页和 run.read、Get 的当前路径、Pause/Resume/Cancel 的 actor 与持久化返回、Nodes 的 seq/scope/node_id 交集、NodeDetail 按完整 exec_key 聚合 node.input/output、ctx_ref、prompt_ref、llm_calls、tool_calls、状态/错误/费用/时间；缺失运行/exec_key、无效查询、未授权、已终态或无活动句柄分别归一到 `ErrRunNotFound`、`ErrBadRequest`、`ErrForbidden`、`ErrRunState`，`errors.Is` / `Is*` 可判断；详情只返回同运行事件里的引用，不读取 blob 正文；追加 K432 场景：不可读记录占满原始页时返回空 items 但保留推进的游标，顺游标走到底无重复/漏项；同节点不同 attempt/Scopes 的调用不串入详情，即使同一执行的显示 Path 不同也按规范化执行键匹配；至少两条同执行模型调用有非零费用，返回费用之和且不重复计投影费用。正例事件/Loc/WsRef/枚举均符合 `C.06.02`、`C.06.05`，不得用非法引用、虚构执行键或非法策略值代替正例
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-10 | R21/K464：明确 `app.Open` 是 M1 唯一内核组装入口且单次创建 Engine；B.02 传递同一 App 给 API，并在 SSE/HTTP shutdown 后调用 App.Close | 消除 B.02 并列 `engine.New` / `app.Open` 造成的双重组装歧义，明确 App/Engine 生命周期归属 |
| 2026-12-05 | 新建：产品层入口。`internal/app/app.go`（B.06-R3）原来没有实施叶子；内核需要的内置资产 `fs.FS`（K408）要有人嵌入 | `P.09` K411 |
| 2026-12-06 | R21/Q46：`go:embed` 改为嵌入 `internal/app/assets/schema/` 的同步副本，`assets.FS` 用 `fs.Sub` 返回 schema 根；白名单增加该目录，T1 增加副本与源一致性检查 | `P.09` K424 |
| 2026-12-06 | K426/Q51：产品层入口扩展图服务修复范围，新增 `internal/app/graph/` 与 `B0600-T3`，向 API 暴露列表、读取、改标题、校验和具名错误出口，解除 B.04.01 的 depcheck 阻塞；恢复接口仍由存储修复片提供 | `P.09` K426；沟通.md Q49、Q50、Q51 |
| 2026-12-06 | K428/Q53：产品层入口继续扩展 OpsService，新增 `internal/app/ops/` 与 `B0600-T4`，向 API 暴露 Submit、History、Undo、Redo、RevertOp 及具名错误出口；无可撤销归一为成功空 applied，GraphConflictDetails 由产品层统一构造 | `P.09` K428；沟通.md Q53 |
| 2026-12-06 | K429/Q55：OpsService 方法显式接收 `gen.Actor`，History 使用产品层 `HistoryQuery`，不新增 `gen.OpQuery`；同一产品修复范围预留 `RunService`、`RunQuery`、`NodeQuery` 和运行错误判断，解除后续 B.04.03 的 depcheck 阻塞 | `P.09` K429；沟通.md Q55 |
| 2026-12-06 | K428 补充：B.04.02 先交付不依赖 OpsService 的 History/Undo/Redo/Revert，Submit、无可撤销空 applied 和错误映射待 OpsService 实现后回补 | `P.09` K428；沟通.md Q54 |
| 2026-12-07 | K431：补齐预留的 RunService 产品层实现及 M1 行为、T5；覆盖启动、列表、概览、控制、节点投影与详情、授权和错误归一；B.04.03 保持 HTTP 适配边界 | `P.09` K431；沟通.md Q56 |
| 2026-12-07 | K432/Q58：允许授权过滤后的短页/空页，沿用原始页游标；NodeDetail 按 C.06.05 的规范执行键筛选事件，节点费用仅累加该执行的模型调用；T5 增加授权分页、跨迭代隔离、费用及合法夹具断言；修正 RunStart 不含 budget 的描述，白名单逐个补列现有 runs 实施文件 | `P.09` K432；沟通.md Q58 |
| 2026-12-07 | K434/Q63：在 GraphService 增加 Restore，调用 E.07.07 交付的 GraphRepo.Restore 并把 ErrNotFound 保持为产品层错误；B.0600-T3 验收恢复行为，HTTP 路由与端到端断言由 B.04.01 完成 | `P.09` K434；沟通.md Q63 |
| 2026-12-08 | 状态改为“冻结”：M1-⑦ squash 合并进代码仓库 `main`，提交 `23d1ac6` | m1-api 片级门禁与交叉评审通过；`G.02.06-R21` |
