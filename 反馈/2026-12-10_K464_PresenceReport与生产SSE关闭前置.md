# PresenceReport 与生产服务接线前置不一致

- 日期：2026-12-10
- 发现：按 K464 后续工作安排，对 Presence、生产 App 装配及 SSE 关闭前置做只读核对。
- 设计依据：设计仓库 `797931d383e1856c892a992741098412e7b3a99f`；代码依据：当前代码 main `df5c60e`。
- 状态：设计裁决已按 R21 登记至 P.09 K464（本地设计分支待提交/推送）；Presence/API/生产/SSE 的代码前置仍未实施。本报告只核对设计和排程，没有修改产品代码、schema、生成物，也未运行测试。

## 证据

1. **发现时** `B.04.15` 为冻结状态，§4.2 和 `schema/api.schema.json` 均没有 `PresenceReport`；但 `B.05.04` §5、T4 要求 `POST /api/v1/graphs/{id}/presence` 按该结构校验并广播 presence。`B.05.04` 白名单不允许修改 `schema/` 或生成物，不能由实施者自行补协议。该缺口现已按 R21 在 `B.04.15` 增补契约并提交待推送。
2. `C.06.03` 的 `DataPresence` 是图事件载荷，不是 HTTP 请求结构。不能从它推断请求字段、actor 来源、cursor 坐标或 scope 的信任边界与映射规则。
3. `B.02` §5 同时写 `engine.New` 和 `app.Open`，而现有 `app.Open` 本身创建 Engine；照文档实现会重复创建。当前 `cmd/anydoor/run.go` 直接调用 `api.NewServer`，未传 `App`，也未完成 blob store 与 `app.Open` 的装配。
4. `B.01` 要求关闭时先处理 SSE，再停止运行管理器及存储；`B.05.03` 要求服务关闭时发送 `event: shutdown`，但 `B.05.01` 的 Center、当前 `engine/obs.Hub` 与 `api.Server` 都没有服务级关闭入口。`B.02` 也没有可调用的 API 流关闭钩子。
5. `P.09` 已登记 K464；其契约字段和SSE关闭所有权现按 R21 具体化。该报告作为发现时的路径级证据留存，不新增裁决；相关产品实施仍须等待前置叶按序交付。

## 影响与请求

在 `PresenceReport` 的字段、必填性、actor 来源、cursor 坐标语义、scope 格式、请求到 `DataPresence` 的映射，以及 `api.schema.json` 的版本处理明确前，B.04.15/B.05.04 的 Presence 契约不能安全实施；B.02 的 App 装配与 SSE 关闭顺序也需要统一所有权后再实现。

请设计方按 R21 复核 B.04.15，并同步修订 B.05.04 的 T4 契约引用；同时明确 SSE 服务级关闭接口由 B.05.01、B.05.03、B.05.04、B.02 中哪一层提供与调用。若裁决改变 `DataPresence`，再单独重开 C.06.03 并按契约流程同步 schema/生成物；在裁决前不得猜测或直接改契约。

## 建议的排程边界

先完成契约与关闭所有权裁决，再按依赖顺序实施 B.04.15、B.05.01/B.05.02/B.05.03/B.05.04，最后由 B.02 接入一次 `app.Open` 和服务关闭钩子。本报告只登记阻塞，不替代裁决或任务包。
