# E.03.05 Registry 目录视图

| 项 | 内容 |
|---|---|
| 编号 | E.03.05 |
| 类型 | 实施 |
| 上级 | E.03 schema 注册与校验 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | E.03.01、C.03、C.13、C.12、B.04.15、P.09 K461 |
| 最后修改 | 2026-12-09 |

## 1. 职责

提供注册表四类条目的只读目录快照，向产品层同时给出可查询引用、包归属、完整定义与同一快照的 Hash。目录包含已成功安装的运行时扩展，不能靠重新读取静态资产替代。

## 2. 不做什么

- 不改既有 View、TypeSource、Snapshot、Live 的接口或查询语义，不迫使既有测试替身实现目录方法。
- 不改安装、卸载、哈希算法、定义校验、名字归属或持久化。
- 不解析角色卡继承，不做 HTTP、产品筛选、ETag 或模型目录。
- 不修改 E.03.01 冻结设计；本独立叶在相同包内新增兼容能力。

## 3. 继承的上级约束

E.03-R1–R4、E.03.01 的快照/归属不变量、INV-02、INV-17、INV-19、G.02.05、G.14。

## 4. 接口

新建 `engine/schema/catalog.go`，全部类型为内核公开的只读 Go 类型，不新增 schema 或生成类型。

```go
type NodeDefEntry struct {
    Ref     gen.NodeTypeRef
    Package string
    Def     *gen.NodeDef
}
type TypeEntry struct {
    Ref     gen.TypeRef
    Package string
    Def     *gen.TypeDef
}
type RecipeEntry struct {
    Ref     string
    Package string
    Def     *gen.Recipe
}
type RoleCardEntry struct {
    Ref     string
    Package string
    Def     *gen.Rolecard
}
type CatalogView interface {
    View
    NodeDefEntries() []NodeDefEntry
    TypeEntries() []TypeEntry
    RecipeEntries() []RecipeEntry
    RoleCardEntries() []RoleCardEntry
}
func (r *Registry) Catalog() CatalogView
```

Catalog 返回调用当时 state 的不可变视图；后续安装/卸载不影响其四类枚举、继承查询或 Hash。可直接由同包内的 state 实现扩展接口，Registry.Catalog 在新文件中调用既有 r.state；不修改冻结 View 接口。

## 5. 数据结构

复用 state 的 nodedefs/types/recipes/rolecards 与 owner 映射。目录项的 Package 将内部 builtinOwner（空串）转为 `core`，扩展包保留注册时的包名；不用名称外形猜包归属。Def 指针和嵌套内容与 View 相同，只读；每次枚举返回新的外层切片，调用方替换/重排切片元素不影响其他调用或注册表。

## 6. 行为

1. NodeDefEntries 与既有 NodeDefs 的可查询集合一致：每个查找键取已安装的最高次版本。内置引用就是节点名；扩展引用为 `包名/名称@主版本`，Def.Version 保留实际最高次版本。按 Ref 的 Go 字符串字典序稳定排序。
2. TypeEntries 每个 `名称@主版本` 取最高次版本；Ref 用实际 `名称@主.次`，Def.Major/Minor 一致，按 Ref 字符串序排序。保留其他主版本。
3. RecipeEntries 与 RoleCardEntries 列出全部已注册的 `名称@版本` 精确键，按 Ref 字符串序排序；不把多个整数版本合并为一个。角色卡 Def 保持原始继承声明，不合并。
4. 空目录返回非 nil 空切片。CatalogView.Hash 与该快照继承的 View.Hash 相同，不重新计算或缩减为目录可见项哈希。
5. 同一个 CatalogView 的枚举、NodeDef/Type/Recipe/RoleCard 查询及 Hash 必须来自同一个 state；不得在一个枚举过程中反复调用 Live 读取不同 state。
6. 安装失败不产生新目录；安装/卸载成功后重新调用 Registry.Catalog 才看到变更。调用方只按只读约定使用 Def，不向其写入。

## 7. 不变量

- 旧 View 及其所有实现者不增加方法要求。
- 每个目录引用均能在同一个快照按既有查询语义找到对应定义。
- 包归属来自注册表 owner；四类目录及 Hash 属于同一时刻的注册状态。
- 安装顺序不同但内容相同，目录排序及 Hash 相同。

## 8. 错误处理

目录枚举不新增错误类型；注册/安装失败沿用 E.03.01 错误。调用方不得将目录当作读写入口。

## 9. 性能与资源

Catalog 只捕获一次 state 指针；枚举只分配结果切片与排序键，不重新编译 schema、解析 YAML、加后台任务或执行模型调用。

## 10. 验收标准

1. 内置四类目录、包归属、引用和顺序准确，空目录返回空数组形状。
2. 同包多个主/次版本按上述选取规则枚举；配方/角色卡保留各精确版本。
3. 捕获 Catalog 后安装/卸载，不影响旧快照及 Hash；新 Catalog 反映成功变化。
4. 既有 View/Live/Snapshot 和原全部 Registry 测试继续成立。

### 实施卡

- 要建 / 要改的文件：`engine/schema/catalog.go`、`engine/schema/catalog_test.go`。
- 不许碰的文件：`schema/`、`gen/`、`internal/`、`cmd/`、`web/`、`engine/schema/registry.go`、`engine/schema/view.go`、其他包的实现文件；不修改 E.03.01 冻结设计。
- 函数签名：以本叶 §4 为准；Registry.Catalog、state 的新枚举方法均定义在 catalog.go。
- 测试用例：
  - `E0305-T1 内置目录与归属`：内置13节点、17类型、6配方、7角色卡的引用、core归属和排序；每项可由同一Catalog查到；新建空Registry四类均为空切片。
  - `E0305-T2 版本选择与扩展`：公开Install安装一个含四类条目的合法包；节点/类型每主版本取最高次版本，配方/角色卡保留全部版本，扩展包归属准确。
  - `E0305-T3 快照与哈希一致`：捕获后安装/卸载，旧目录/查询/Hash不变，新目录反映变化；失败安装不改变任何目录或Hash；不同安装顺序目录与Hash一致。
  - `E0305-T4 只读接口兼容`：每次返回独立外层切片，重排或替换结果切片元素不污染后续目录；View旧接口实现者无需新增方法，既有Registry语义不变。
- 允许使用的依赖：标准库、gen、engine/schema 同包已有能力及测试工具，不新增依赖。
- 禁止事项：G.02.05 全部；不修改契约/生成物/哈希算法，不放宽既有测试，不调用真实模型 API。
- 完成标志：G.14 全部条件；`go run ./tools/relay check E.03.05` 全部通过。

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 状态改为冻结，登记合并提交 `a5789d4` | `m1-registry-catalog` 通过父方O.02适用门禁、relay slice及11/0/0独立交叉评审后squash进main |
| 2026-12-09 | 新建已审独立目录快照叶，保持旧View接口兼容，定义四类条目及稳定引用/归属/Hash | P.09 K461；静态资产不能枚举运行时注册条目 |
