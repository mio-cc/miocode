# B.06.00 产品层入口

| 项 | 内容 |
|---|---|
| 编号 | B.06.00 |
| 类型 | 实施 |
| 上级 | B.06 app 产品层 |
| 下级 | 无 |
| 状态 | 已审 |
| 素材 | `B.06-R3`、`B.06-R4`；`E.01.01`；`B.01` §3；`P.09` K411 |
| 最后修改 | 2026-12-05 |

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
1. `Open` 调 `engine.New(engine.Deps{Store, Blobs, Clock, Secrets, Assets: assets.FS, Models, Pools, Instance, Logger})`；内核组装失败原样返回错误。
2. `internal/app/assets/schema/` 是构建前从仓库 `schema/` 同步的嵌入副本：包含根下全部 `*.schema.json` 和 `builtin/`（不含 `examples/`）。`assets.FS` 用 `fs.Sub` 把 `schema/` 子目录作为根交给内核；`assets_test.go` 逐项核对副本和仓库源一致，并确认没有 `examples/`。同步步骤不得修改源 `schema/` 或生成 `gen/`。嵌入在编译时完成，和 `schema/builtin/messages` 的嵌入互不相干。
3. 演示模式（`--fake-llm`）由 `engine.ModelConfig.Demo` 表达，本叶子不做别的处理。

## 6. 不变量
- `internal/app` 不 import `internal/api`、`internal/sse`（`B.01` §2，`tools/depcheck` 检查）
- 程序运行时不依赖仓库目录：内置资产全部来自嵌入

## 7. 错误处理
内核组装失败：返回带原因的错误，不留下半初始化的 `App`。

## 8. 验收标准
1. 用 `memstore`、内存 blob、假密钥解析器打开 `App`，内核注册表里有 13 个内置节点定义
2. 嵌入的资产里有全部 `*.schema.json` 和 `builtin/` 的四个目录，没有 `examples/`

### 实施卡
- 要建 / 要改的文件：`internal/app/app.go`、`internal/app/app_test.go`、`internal/app/assets/assets.go`、`internal/app/assets/assets_test.go`、`internal/app/assets/schema/`、`internal/app/graph/`、`internal/app/ops/`、`internal/app/runs/`
- 不许碰的文件：`schema/`、`gen/`、`engine/`、`internal/api/`、`internal/sse/`、其他包的实现文件
- 测试用例：
  - `B0600-T1 打开与资产`：`Open` 成功；`Engine().Registry().Snapshot()` 里有 13 个内置节点定义；`Assets()` 能读到每个 `*.schema.json`，读不到 `examples/` 下的任何文件，并逐项确认 `internal/app/assets/schema/` 与仓库 `schema/` 源一致
  - `B0600-T2 内核组装失败`：`Options` 缺必填项（如 `Instance` 为空）时 `Open` 返回错误，错误里写明缺的是哪一项
  - `B0600-T3 图服务错误出口`：图服务把存储/Op 错误归一为 `ErrNotFound`、`ErrConflict`、`ErrInvalidGraph`，`errors.Is` 可判断；列表、读取、改标题、校验的成功路径由 B.04.01 调用
  - `B0600-T4 Op 服务错误出口`：OpsService 把 Op 错误归一为 `ErrNodeLocked`、`ErrEstopped`、`ErrForbidden`、`ErrBadRequest`，`Is*` 可判断；无可撤销归一为成功空 applied
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-05 | 新建：产品层入口。`internal/app/app.go`（B.06-R3）原来没有实施叶子；内核需要的内置资产 `fs.FS`（K408）要有人嵌入 | `P.09` K411 |
| 2026-12-06 | R21/Q46：`go:embed` 改为嵌入 `internal/app/assets/schema/` 的同步副本，`assets.FS` 用 `fs.Sub` 返回 schema 根；白名单增加该目录，T1 增加副本与源一致性检查 | `P.09` K424 |
| 2026-12-06 | K426/Q51：产品层入口扩展图服务修复范围，新增 `internal/app/graph/` 与 `B0600-T3`，向 API 暴露列表、读取、改标题、校验和具名错误出口，解除 B.04.01 的 depcheck 阻塞；恢复接口仍由存储修复片提供 | `P.09` K426；沟通.md Q49、Q50、Q51 |
| 2026-12-06 | K428/Q53：产品层入口继续扩展 OpsService，新增 `internal/app/ops/` 与 `B0600-T4`，向 API 暴露 Submit、History、Undo、Redo、RevertOp 及具名错误出口；无可撤销归一为成功空 applied，GraphConflictDetails 由产品层统一构造 | `P.09` K428；沟通.md Q53 |
| 2026-12-06 | K429/Q55：OpsService 方法显式接收 `gen.Actor`，History 使用产品层 `HistoryQuery`，不新增 `gen.OpQuery`；同一产品修复范围预留 `RunService`、`RunQuery`、`NodeQuery` 和运行错误判断，解除后续 B.04.03 的 depcheck 阻塞 | `P.09` K429；沟通.md Q55 |
| 2026-12-06 | K428 补充：B.04.02 先交付不依赖 OpsService 的 History/Undo/Redo/Revert，Submit、无可撤销空 applied 和错误映射待 OpsService 实现后回补 | `P.09` K428；沟通.md Q54 |
