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
- 不含业务逻辑：会话管理在 `B.06.01`，设置在 `B.06.03`，其余在各自的叶子。
- 不读配置文件、不开数据目录（`cmd/anydoor` 做好了传进来，`B.02`）。

## 3. 继承的上级约束
`B.06-R1`–`R4`、`B.01` §2（`internal/app` 不 import `internal/api`、`internal/sse`）、`E.03-R4`、`S.03-R3`。

## 4. 接口
```go
// internal/app/assets/assets.go
package assets

import "embed"

//go:embed all:*.schema.json all:builtin
var FS embed.FS   // 根就是仓库的 schema/ 目录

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

// App 是产品层给接口层的入口；方法随各产品叶子交付逐个加（本叶子只有 Open、Engine、Assets）。
type App struct{ /* 私有 */ }

func Open(ctx context.Context, o Options) (*App, error)   // 组装内核，失败返回错误
func (a *App) Engine() *engine.Engine
func (a *App) Assets() fs.FS
func (a *App) Close(ctx context.Context) error
```

## 5. 行为
1. `Open` 调 `engine.New(engine.Deps{Store, Blobs, Clock, Secrets, Assets: assets.FS, Models, Pools, Instance, Logger})`；内核组装失败原样返回错误。
2. `assets.FS` 用 `go:embed` 嵌入仓库 `schema/` 目录下所有的 `*.schema.json` 和 `builtin/`（不含 `examples/`：那是测试用的样例，不进程序）。嵌入在编译时完成，和 `schema/builtin/messages` 的嵌入互不相干。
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
- 要建 / 要改的文件：`internal/app/app.go`、`internal/app/app_test.go`、`internal/app/assets/assets.go`、`internal/app/assets/assets_test.go`
- 不许碰的文件：`schema/`、`gen/`、`engine/`、`internal/api/`、`internal/sse/`、其他包的实现文件
- 测试用例：
  - `B0600-T1 打开与资产`：`Open` 成功；`Engine().Registry().Snapshot()` 里有 13 个内置节点定义；`Assets()` 能读到每个 `*.schema.json`，读不到 `examples/` 下的任何文件
  - `B0600-T2 内核组装失败`：`Options` 缺必填项（如 `Instance` 为空）时 `Open` 返回错误，错误里写明缺的是哪一项
- 允许使用的依赖：标准库 + `G.10` 已登记依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-05 | 新建：产品层入口。`internal/app/app.go`（B.06-R3）原来没有实施叶子；内核需要的内置资产 `fs.FS`（K408）要有人嵌入 | `P.09` K411 |
