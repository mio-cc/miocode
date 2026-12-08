# B.06.06 Blob 引用可见性与脱敏

| 项 | 内容 |
|---|---|
| 编号 | B.06.06 |
| 类型 | 实施 |
| 上级 | B.06 app 产品层 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `B.06-R1`–`R4`、`B.04.03` §4/§5、`E.08`、`E.07.01`、`C.06.02`、`G.12` |
| 最后修改 | 2026-12-09 |

## 1. 职责

给接口层提供受产品层权限控制的工作区内容读取服务。服务接收当前 `gen.Actor` 和 `ws://sha256:...` 引用，先确认引用属于该操作者可读的图、运行或会话，再读取内容并按 `G.12-R7` 做二次脱敏；接口层只负责 HTTP 路由、Range 解析、响应头和错误映射。

本叶子是 `B.04.03` 的前置修复片，片名为 `m1-blob-visibility`。`B.04.03` 的 `GET /blobs/{ref}` 在本叶子合并后接 `App.Blobs()`；不把图、运行、会话的引用判断或脱敏逻辑写进 `internal/api`。

## 2. 不做什么

- 不修改 `engine/blob`、`engine/store`、`schema/`、`gen/` 或内容寻址格式。
- 不建立引用计数、垃圾回收、上传、删除或内容修改接口；回收归 `B.09`。
- 不实现消息存储；M1 会话消息仍由 `B.06.01` 留到 M4，本叶只识别已经存在的会话元数据和会话事件中的引用。
- 不把密钥库里的明文读出来；脱敏只处理已经写入工作区的内容。
- 不在服务里实现 HTTP Range。服务返回完整的脱敏内容，`B.04.03` 在脱敏结果上执行 Range，避免按原文偏移泄露未脱敏字节。

## 3. 继承的上级约束

`B.06-R1`–`R4`、`B.01` §2、`B.04-R1`–`R4`、`B.04.03` §5、`E.08` §4–§7、`G.12-R6`–`R8`、`INV-22`。

## 4. 接口

```go
// internal/app/app.go
// BlobService 是接口层唯一可以使用的工作区内容读取入口。
type BlobService interface {
    Open(ctx context.Context, actor gen.Actor, ref gen.WsRef) (io.ReadCloser, BlobMeta, error)
}

// BlobMeta 是脱敏后内容的元信息；Size 是脱敏后字节数。
type BlobMeta = blob.Meta

func (a *App) Blobs() BlobService
```

`internal/app/blob/` 提供实现。实现可以依赖 `engine.Engine` 的公开 `Store()`、`Blobs()`、`Ops()`、`Authz()` 方法；读取事件必须经 `Engine.Store().Events().RunRange` / `SessionRange`，`Engine.Events()` 是写入器，不作为读取入口。`internal/api` 不得绕过 `App.Blobs()`。`BlobMeta` 的字段为 `Size int64`、`MediaType string`，别名指向产品层 blob 子包的 `Meta`，不把内核类型暴露给 API。

生产构造使用 `Engine.Authz()`；blob 子包可以提供包内的构造接缝，让同包测试注入 `authz.Checker` 假对象以验证允许、拒绝和检查错误。此接缝不进入 `App` 的公开接口、不修改 `engine.Deps` 或内核授权桩。

## 5. 引用可见性

1. 引用先按 `E.08` 的 `ws://sha256:<64 位十六进制>` 完整格式校验；当前内核没有导出的 `ParseRef`，本子包用标准库做入口校验，不新增内核接口。格式错误返回 `ErrBlobBadRef`，不调用底层存储。
2. 不存在、不可读、引用没有出现在任何可读对象中，统一返回 `ErrBlobNotFound`。接口层把它们统一映射为 `not_found`，不通过错误差异泄露某个引用是否存在。
3. 图引用：分页读取未删除图的元信息；对每张图按 `graph.read` 检查 actor，再用公开 `Ops().Read(ctx, graphID, "main", 0)` 读取 M1 主分支最新图文档，递归扫描 `g.Doc()` 的 JSON 字符串值，完整值等于目标 `WsRef` 才算引用。M1 不扫描历史版本、其他分支、JSON 对象键名或普通文本中的相同子串；运行快照由下一项处理。
4. 运行引用：分页读取运行元信息。`RunMeta.SnapshotRef` 按 `run.read` 检查；运行事件中的输入、输出、提示词、模型调用、工具调用和上下文引用按 `trace.read` 检查。授权 `Target.Graph` 使用该运行的 `GraphID`，与既有 RunService 相同。事件用 `Engine.Store().Events().RunRange` 分页读取，按原始事件 `Data` 递归扫描完整 JSON 字符串值，不读取 blob 正文来判断权限。
5. 会话引用：M1 没有会话 owner 字段，接受本节第 7 项的本机身份后，分页读取未删除会话元数据及 `Engine.Store().Events().SessionRange`。会话挂图只作为图的可见性入口，仍须对挂载图执行 `graph.read`；会话事件引用须对该会话至少一张仍存在、未删除的挂图通过 `trace.read`，授权目标使用该图 ID。没有可读挂图时不授权事件引用。M1 没有消息仓库且当前会话元数据没有正文引用，不新增消息写入或虚构消息数据；测试可以预置符合已有会话事件契约的事件，验证读取兼容性。
6. 所有授权检查使用生成的动作常量：图使用 `gen.ActGraphRead`，运行快照使用 `gen.ActRunRead`，运行事件和会话事件内容使用 `gen.ActTraceRead`。只有 `authz.EffectAllow` 放行，拒绝、需审批或其他效果都视为不可读；M1 的 `authz.Fixed` 放行不替代引用归属检查。
7. 有效本机调用者精确限定为 `kind=user,id=local` 和 `kind=external,id=anydoorctl`，后者按 `B.03.05` 代表本地用户。其余身份（含 kind/id 缺失）统一返回 `ErrBlobNotFound`，不读取存储来探测其引用。所有正常存储未找到错误归一为 `ErrBlobNotFound`，存储扫描或授权器的其他错误保留错误链且不带正文，不伪装成已授权或忽略后继续返回内容。
8. 发现可读引用后才调用 `Engine.Blobs().Get`。底层 `blob.ErrNotFound` 也归一为 `ErrBlobNotFound`；其他读取/校验错误保留错误链并返回，不静默跳过损坏内容。

## 6. 脱敏

1. 服务完整读取底层 blob，再返回一个新的可读流；原始 blob 不修改，`BlobMeta.Size` 使用脱敏后字节数，`MediaType` 保留原值。
2. 对 `text/*`、JSON、YAML、Markdown 和合法 UTF-8 内容按 `G.12-R7` 执行键和值脱敏：键名包含 `key`、`secret`、`token`、`password`、`authorization`、`cookie` 的值替换为 `[REDACTED]`；`Bearer `、`sk-`、`AIza` 凭据前缀及其后连续非空值整体替换为 `[REDACTED]`。键名匹配大小写不敏感，保留字段名、引号、分隔符和换行。长度 ≥ 32 的随机串采用确定性保守判据：连续 ASCII 单词由 `[A-Za-z0-9_+/-]` 组成（可有末尾 `=`），长度至少 32，且含大写、小写、数字、符号四类中的至少三类，或整体是至少 32 位的十六进制串；匹配后整串替换。此判据优先防泄露，允许误脱敏，不宣称可以识别任意编码的密钥。
3. 非文本内容不做字符替换，保持原始字节和媒体类型；服务仍必须先完成引用可见性判断。Range 在脱敏完成后由 HTTP 层应用。
4. 脱敏失败不返回原文；返回错误并记录不含正文、密钥或 token 的诊断信息。服务测试不得把真实凭据写进仓库，只使用明显的哨兵字符串。

## 7. 不变量

- 不可读引用与不存在引用的公开错误相同。
- 任何从 `App.Blobs()` 返回的文本都已经过脱敏；调用方不能拿到未脱敏 reader。
- Range 偏移只作用于脱敏后的字节序列。
- 同一个引用的底层内容不被修改，重复读取得到相同脱敏结果。
- 服务不调用模型、不写图、不写运行状态、不写会话状态。

## 8. 错误处理

| 情况 | 产品层错误 | API 映射 |
|---|---|---|
| 引用格式错误 | `ErrBlobBadRef` | `bad_request` |
| 不存在、不可读、未出现在可读对象中 | `ErrBlobNotFound` | `not_found` |
| 底层内容损坏或脱敏失败 | 保留错误链 | `internal`，日志不含正文 |
| actor 不属于有效本机调用者（含字段缺失） | `ErrBlobNotFound` | `not_found` |

`internal/app/app.go` 暴露 `ErrBlobNotFound`、`ErrBlobBadRef` 和 `IsBlobNotFound`、`IsBlobBadRef`；不得新增契约错误码。

## 9. 验收标准

1. 图文档中出现的可读 `WsRef` 可以通过服务打开；未出现的引用和不可读图引用统一为 `ErrBlobNotFound`。
2. 运行元信息和运行事件中的可读引用分别按 `run.read` / `trace.read` 检查；同一引用不因事件或图外的相同字符串而越权。
3. 会话挂图和会话事件引用按当前用户可见范围处理；M1 不实现消息存取，不伪造消息数据。
4. 含 `api_key`、`Authorization: Bearer`、`sk-` 和 `password` 哨兵的文本返回后均无原文，`[REDACTED]` 出现，底层 blob 仍保持原文。
5. 脱敏改变长度时，返回的 `BlobMeta.Size` 与 reader 实际字节数一致；B.04.03 在该结果上做 Range。
6. 不存在、不可读、损坏和格式错误场景均有断言；测试不访问网络、不调用真实模型 API、不读取工作区以外文件。

### 实施卡

- 要建 / 要改的文件：`internal/app/app.go`、`internal/app/app_test.go`、`internal/app/blob/blob.go`、`internal/app/blob/blob_test.go`、`internal/app/blob/redact.go`、`internal/app/blob/redact_test.go`
- 说明：`internal/app/app.go` 只许追加本叶子的 `BlobService`、`BlobMeta`、错误出口、`App` 字段、`Blobs()` 入口及 Open 中构造该服务所需的接线；不改已有服务的构造或行为。`internal/app/blob/` 只许使用 `engine.Engine` 的公开方法；不得改 `internal/app/runs/`、`internal/app/session/`、`engine/`、`engine/store/`、`engine/blob/` 或 `internal/api/`。
- 不许碰的文件：`schema/`、`gen/`、`engine/`、`engine/store/`、`engine/blob/`、`internal/api/`、`internal/app/runs/`、`internal/app/session/`、`tools/relay/`、`tools/ci/`、`tools/build/`
- 测试用例（测试名必须以编号开头）：
  - `B0606-T1 图引用可见性`：可读图文档中的 `WsRef` 可以打开；图外引用返回 `ErrBlobNotFound`
  - `B0606-T2 运行引用授权`：快照引用走 `run.read`，运行事件引用走 `trace.read`；用包内 fake Checker 断言动作、所属图目标和拒绝归一，拒绝时不读取 blob 或泄露存在性
  - `B0606-T3 会话引用范围`：挂图引用可打开；使用合法预置会话事件验证内容读取及挂图 `trace.read` 拒绝；M1 不新增或读取消息仓库
  - `B0606-T4 脱敏`：key、secret、token、password、Authorization、Bearer、sk-、AIza 及长度 ≥ 32 的随机串哨兵均被替换，嵌套对象和多行值不能泄露，原始 blob 不变
  - `B0606-T5 脱敏后元信息`：输出字节数和 `BlobMeta.Size` 一致，媒体类型保持
  - `B0606-T6 错误归一`：坏引用、缺失引用、不可读引用、无效 actor 分别按文档映射；缺失与不可读的错误相同，存储或授权检查异常返回错误且不读取内容
  - `B0606-T7 App 入口`：`App.Blobs()` 返回服务，使用 memstore、内存 blob、固定时钟和假密钥解析器组装成功；`user:local` 与 `external:anydoorctl` 均能读取已授权引用，其他 actor 被拒绝
- 允许使用的依赖：标准库 + 已登记仓库依赖；不新增依赖
- 禁止事项：`G.02.05` 全部
- 完成标志：`G.14` 全部条件；独立验证与交叉评审通过

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-08 | 新建：产品层 blob 引用可见性与脱敏服务，独立成片 `m1-blob-visibility`；B.04.03 的 T7 在本叶合并后接入 | `P.09` K451；沟通.md Q91；复查发现 `internal/api` 只有 `engine.Blobs()`，缺少可见性与脱敏产品层边界 |
| 2026-12-09 | 状态改为“冻结”，登记代码仓库合并提交 `5f3b658` | `m1-blob-visibility` 最终 relay slice、独立验证和交叉评审、O.02 gates 全部通过；按 `G.02.06-R21` |
