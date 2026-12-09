# B.06.08 资源目录 facade

| 项 | 内容 |
|---|---|
| 编号 | B.06.08 |
| 类型 | 实施 |
| 上级 | B.06 app 产品层 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | B.06-R3、E.03.05、E.03.02、E.13.05、E.10.01、E.10.05、E.10.08、B.04.15、P.09 K461 |
| 最后修改 | 2026-12-10 |

## 1. 职责

向 API 提供节点定义、类型、配方、解析继承后的角色卡及离线模型目录；业务在 `internal/app/catalog`，App 只组装并统一导出。实施前置为 E.03.05 交付；B.06.09 先合并，避免并发修改 app.go。

## 2. 不做什么

- 不重解析 App.Assets 的 YAML 来冒充运行时目录；不绕过 Registry.Catalog。
- 不改 schema、生成物、注册表查询语义、角色卡继承算法、HTTP 或错误码。
- 不做模型联网发现、ListModels、测试连接、密钥解析或真实模型调用；M1 提供方配置由 App.Open 注入且运行期间保持静态。
- 不实现节点库条目、扩展管理、角色卡保存、子图库、连接/提供方管理、价格表或 token 计数。
- 不修改已冻结 B.06.00/B.06.01 设计；本独立叶授权产品层兼容增量。

## 3. 继承的上级约束

B.06-R1–R4、B.01、B.04.15、E.03.05 的只读目录快照、C.04.02、C.13.02、E.13.05、INV-17、INV-19、INV-22、G.02.05、G.14。

## 4. 接口

新建 `internal/app/catalog/catalog.go`，定义下列查询与实现：

```go
type DefQuery struct { Category, Q string }
type Service struct { /* 私有：Engine 与已配置模型的公开标识列表 */ }
func New(e *engine.Engine, providers []llm.ProviderConfig) *Service
```

New 从传入配置提取并复制 provider/model 标识，不长期持有 URL、Auth、Headers 或密钥名；通过 Engine.Models().Client 获取合并能力，通过 Engine.DefaultModel 添加演示默认模型。不能假设 llm.Source 有 Providers 方法，也不要求更改该接口。

`internal/app/app.go` 定义公开接口和别名；同一个 catalog.Service 同时实现两接口：

```go
type DefQuery = catalog.DefQuery
type DefsService interface {
    NodeDefs(ctx context.Context, q DefQuery) ([]gen.NodeDefItem, string, error)
    NodeDef(ctx context.Context, ref string) (gen.NodeDefItem, string, error)
    Types(ctx context.Context, layer string) ([]gen.TypeItem, string, error)
    Type(ctx context.Context, ref string) (gen.TypeItem, string, error)
    Recipes(ctx context.Context) ([]gen.RecipeItem, string, error)
    Recipe(ctx context.Context, ref string) (gen.RecipeItem, string, error)
    RoleCards(ctx context.Context) ([]gen.RolecardItem, string, error)
    RoleCard(ctx context.Context, ref string) (gen.RolecardItem, string, error)
    Compat(ctx context.Context, req gen.TypeCompatRequest) (gen.Assign, error)
}
type ModelService interface {
    List(ctx context.Context) ([]gen.Model, error)
}
func (a *App) Defs() DefsService
func (a *App) Models() ModelService
```

前八方法第二返回值为本次结果所属快照的 Registry.Hash。API 用它生成 ETag，不能在服务返回后另读一次 Live.Hash。HTTP 只用 app 与 gen；app.go 不放目录映射或筛选逻辑。

## 5. 数据结构

响应严格使用 gen.NodeDefItem/TypeItem/RecipeItem/RolecardItem/Model，不新增或手写协议类型。catalog.Service 保存已配置模型的 provider/model 标识副本；每次目录调用仅捕获一个 E.03.05 CatalogView。

## 6. 行为

1. App.Open 在内核成功打开后创建 catalog.New(e, o.Models.Providers)，保存在 App；Defs/Models 返回同一服务的不同公开接口。既有 Session、Graph、Ops、Runs、Blobs 出口不改变。
2. 每次节点/类型/配方/角色卡调用捕获一次 Registry.Catalog，所有枚举、详情查询、继承解析与 Hash 都用该快照。Package/Ref 从目录条目取，不自行拼包名或重新读取静态资产。返回定义的可变嵌套 map/切片/指针须与注册表隔离，调用方修改响应不污染后续请求。
3. NodeDefs 在目录集合上筛选：category 非空时精确匹配 Def.Category；q 去掉首尾空白后对 Ref、Def.Name、Description 作不区分大小写的包含查询，多个条件取交集。结果保持 Ref 字符串序。NodeDef 详情保留 View.NodeDef 的引用解析（扩展主版本取最高次版本），输出目录对应的 Ref/Package/实际 Def。
4. Types 的 layer 只允许空、system、business；system 取 Def.System 为真，business 取其余。每项 Chain 从直接父类型到根，沿同一快照 Type 查询并用实际 `名称@主.次` 记录；无父类型时 Chain 省略。缺失父类型、继承环或超过16层属于注册数据错误，带上下文返回，不能静默截断成成功。
5. Type 详情与 View.Type 一致，指定主版本或次版本均解析到该主版本最高已安装次版本。Recipes/RoleCards 列出所有精确版本；详情允许既有 View 的省略版本查询。RoleCard 的初始引用不存在返回目录缺失；存在时必须复用 `engine/ctxasm/prompt.ResolveRoleCard(ref, view)`，列表也逐项按精确 ref 解析，保留子卡自身名称/版本/extends。继承失败带上下文返回，不重写继承算法或跳过坏项。
6. Compat 先用 schema.Parse 解析 src/dst；不接受仍含类型变量的请求，解析失败/未注册的命名类型返回 ErrInvalid。对合法类型调用 schema.Assignable(src, dst, schema.AssignAt{}, 同一快照)，结果原样返回 gen.Assign。协议没有 src_node/dst_container，因此不推断节点来源、不扩请求；依赖生产者的系统类型在无来源上下文时按既有 C2 判定，完整图校验仍保留真实节点上下文。
7. Models.List 只枚举 Open 时显式配置的 ProviderConfig.Models[].ID，加 Engine.DefaultModel（若存在）；Models 为空的提供方不猜测上游模型。按 provider/model 标识去重，Ref=`provider/model`，以第一个 `/` 分成非空两段，模型 ID 可继续含 `/`，最后按 Ref 字符串序排序。重复 fake 默认引用只保留演示源可调用的一项。
8. 每个模型只调用 Engine.Models().Client(provider, model).Caps，保留 quirks → provider → model 覆盖合并及 Upstream 选择结果，映射 Window、MaxOutput 和五个 ModelCaps 布尔值。Priced 在 M1 恒 false；Caps.Efforts 空时省略 Effort，否则按既有顺序转换为 gen.Effort，不填入 EffortMap 不支持的强度。发现负容量或非法 effort 时带上下文返回错误，不猜值、截断或静默省略模型。
9. ListModels/Complete/SecretResolver 一次也不调用；响应不含 URL、Auth、Headers、Keys、Proxy、上游模型配置或密钥名。客户端能力获取失败带上下文返回，不返回半份模型目录。
10. 所有列表空结果均为非 nil 空切片。调用前和必要遍历边界检查 ctx，取消原样返回；不新开 goroutine 或后台刷新。

## 7. 不变量

- 前八项响应与 Hash 属于同一目录快照；注册表变化后下一调用可见新目录。
- 角色卡解析完全复用既有规则；任何响应修改不污染注册定义。
- 模型目录完全离线，只返回协议规定的公开字段与合并能力。
- API 不依赖 engine/schema、engine/llm 或产品子包。

## 8. 错误处理

catalog 包定义独立 ErrNotFound 与 ErrInvalid；app.go 导出 ErrCatalogNotFound/ErrCatalogInvalid 及 IsCatalogNotFound/IsCatalogInvalid（errors.Is）。缺失详情用 ErrNotFound，非法 layer/类型写法/未绑定变量/未知命名类型用 ErrInvalid。其余继承、能力及内部数据错误保留原因，API 按500处理；不能把内部错误或 ctx 取消包装成参数错误。HTTP 映射由 B.04.06 在自己的 handler 白名单内使用现有 notFoundError/badRequestError，不修改错误码。

## 9. 性能与资源

M1 目录规模小，每次捕获一个 state，按需遍历/筛选并复制响应。无资产解析、网络发现或定时器。模型标识只在构造时提取，配置动态管理留后续里程碑。

## 10. 验收标准

1. 经 App.Defs 列表/详情返回四类精确生成结构、正确包归属、筛选、类型继承链及角色卡合并；Hash 与结果快照一致。
2. Compat 使用已冻结类型规则，无请求上下文的向量与既有结果一致；不扩 gen.TypeCompatRequest。
3. App.Models 显式配置、空提供方、演示默认、去重/排序与能力覆盖正确；空 Effort 省略，Priced=false。
4. fake 源或拒绝联网/拒绝取密钥的替身证明目录不调用网络模型或密钥；响应/日志不回显配置字段。

### 实施卡

- 要建 / 要改的文件：`internal/app/app.go`、`internal/app/app_test.go`、`internal/app/catalog/catalog.go`、`internal/app/catalog/catalog_test.go`。
- 不许碰的文件：`schema/`、`gen/`、`engine/`、`internal/api/`、`web/`、其他包的实现文件；不修改 B.06.00/B.06.09 冻结设计或会话实现。
- 函数签名：以本叶 §4、§8 为准；业务与复制在 catalog 子包，app.go 只出口和组装。
- 测试用例：
  - `B0608-T1 四类目录与快照`：内置和公开Install安装的扩展、全部列表/详情、筛选与Hash；新旧快照不混用，修改响应不污染注册表。
  - `B0608-T2 类型链和角色卡继承`：类型层筛选、父到根链与省略；角色卡列表/详情复用文字覆盖和列表追加/!replace；不存在返回具名错误，继承内部错误不静默跳过。
  - `B0608-T3 兼容判定`：从只读 `schema/examples/assign_vectors.json` 取 46 条中无 `src_node`/`dst_container` 的 38 条（其余8条真实节点上下文继续由 E0302-T2 全量覆盖）；通过公开 `Registry.Install` 装入同语义测试包。为避免与Engine内置类型名冲突，包内非producer TypeDef 的 Name 统一加固定 `B0608` 前缀，Extends、向量 src/dst 中对应该定义的 TypeRef，以及 want 的 migrate/reason 文本同步映射；字段、主/次版本、继承、迁移声明不变。`任意`及向量引用的系统producer类型保留内置定义，不在扩展包复制。经 `App.Defs().Compat` 逐项核对向量 want 中的 ok/rule/expand/migrate/reason。单独以普通业务类型为src、内置 `上下文包@1` 为dst、空 `AssignAt` 断言生产者规则C2；另测非法类型、未知命名类型、未绑定变量均返回ErrInvalid。不得修改向量文件或E0302-T2。
  - `B0608-T4 静态模型与能力`：显式模型、空Models提供方、演示默认、重复去重/排序、含斜线model ID；quirks/provider/model覆盖、五布尔能力、effort省略/转换、Priced=false、容量映射准确。
  - `B0608-T5 离线与配置隔离`：拒绝HTTP/Complete/SecretResolver的替身确认调用次数0；JSON响应与日志无配置URL/headers/auth/keys值；能力失败不返回部分目录，取消保留原错误。
  - `B0608-T6 App出口`：App.Defs/App.Models经Open可用且返回上述生成形状；既有会话/图/运行产品出口不被替换。
- 允许使用的依赖：标准库、engine公开接口、gen、已有prompt/schema/llm能力与测试工具；不新增依赖。
- 禁止事项：G.02.05 全部；不改契约/生成物/真实模型调用，不放宽既有测试，不改relay/ci/build工具。
- 完成标志：G.14 全部条件；`go run ./tools/relay check B.06.08` 全部通过。

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-10 | 状态改为冻结，登记代码合并提交 `cb5b438` | 父方O.02所有适用项通过，relay slice覆盖6/6，独立评审18/0/0并squash进main |
| 2026-12-09 | 新建已审产品目录叶，定义四类快照查询、继承与兼容、静态模型配置来源及离线能力映射 | P.09 K461；资源API当前无可调用产品服务 |
