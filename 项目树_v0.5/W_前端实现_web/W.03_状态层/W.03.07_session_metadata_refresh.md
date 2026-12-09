# W.03.07 会话元数据刷新

| 项 | 内容 |
|---|---|
| 编号 | W.03.07 |
| 类型 | 实施 |
| 上级 | W.03 状态层 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | `W.03` §4.3、§6.2，`W.03.05` §4.1、§6.1、§6.4–§6.5，`B.04.09`、`B.06.09`、`C.06.04`、`P.09` K461 |
| 最后修改 | 2026-12-09 |

## 1. 职责

将任意 `session.updated` 当作会话元数据失效通知，按 sid 合并 GET 完整 `Session`，使不同客户端及本地写入后的会话状态保持一致。

## 2. 不做什么

- 不修改 REST/SSE 协议、生成类型、事件 kind 或事件 data schema。
- 不把 `session.updated` 变成可完整重放六字段的事件；事件遗漏字段不代表清除。
- 不负责消息 delta、图元数据刷新或工作区图流的续传语义。
- 不改 `W.03.05` 冻结设计正文；本独立叶只授权其列明的 store/workspace 兼容增量。

## 3. 继承的上级约束

`W.03`（全部）、`W.03.05`、`W.04.01`、`W.04.02`、`C.06.04`、`C.10`、`B.04.09`、`B.06.09`、`G.02.05`、`G.14`。

## 4. 接口

- `SessionIngest` 增加两个入口：`refreshSessionMetadata(sid): Promise<Session>` 与 `invalidateSessionMetadata(sid): void`。refresh 供工作区初次激活、重新启用和调用方确需读取完整 Session 时使用；invalidate 表示收到 `session.updated`、resync/reconnect 缺口或本地写入竞态，推进该 sid 的 wanted generation 并安排刷新。
- `sessionStore.sessionEvent` 收到任意 `Ev.SessionUpdated` 时调用 invalidate；保留 seq 推进和已知字段的即时展示，路由仍走既有 `SessionIngest.sessionEvent`，不改 `eventRouter`。
- `WorkspaceManager.enable` 在 setCurrent 后启动 refresh；会话流 resync 与 `onOpen.reconnected` 先 invalidate，再保留原消息恢复流程。
- `WorkspaceManager.activate` 对完整 Session 的直接 GET 改用 refresh，与 enable 共享相同的在途工作。

## 5. 数据结构

每个 sid 独立维护 wanted/applied generation、dirty 状态、单一刷新 worker 和未完成的本地 Session PATCH 数。GET 代次不以 `updated_at` 比较；不同 sid 可并行。store dispose 使全部未完成代次失效。

## 6. 行为

1. 每个 `Ev.SessionUpdated`（无论 data 只有 `updated_at` 还是也含 title/pinned/activeGraphID）都推进 wanted generation 并安排完整 GET；事件内省略字段不能当作清除或恢复指令。
2. 同 sid 同时至多一个 GET。刷新 worker 记录请求开始时的 generation；只在响应仍覆盖当前 wanted generation，且没有尚未结束的本地 PATCH 时，才整项替换列表中已有 sid、应用现有按 `updatedAt` 的排序并标记该代次干净。未在列表中的 Session 不伪造列表条目，但 refresh Promise 仍返回服务端 Session。
3. 若 GET 响应代次过期则丢弃数据并顺序补取；在新失效发生后调用的 refresh 与已等待中的 refresh 共用 worker Promise，必须等覆盖最新 wanted generation 的成功 GET 后才 resolve，不能把较早已过期响应返回为最终结果。连续失效合并成有界的顺序 GET，不同 sid 独立。
4. GET 失败时若请求代次已经过期，丢弃该次失败并继续追赶最新代次；若最新代次 GET 失败，保留已有数据和 dirty、释放 worker 并向显式 refresh 调用方 reject 原错误，不自动轮询/无界重试。由事件、resync/reconnect 等 void 入口启动的 worker 必须捕获错误，不能产生未处理拒绝。后续事件、resync/reconnect、重新启用或显式 refresh 可重试。
5. 对每个本地会改写 Session 的 PATCH，在请求开始前推进该 sid 的代次并登记未完成写入；可能与本叶竞态的入口包括现有 `optimistic`（标题/置顶）、`attachGraph`、`saveLastLocation`。在任一本地写入未结束时，刷新 worker 可收束已过期 GET，但不得启动或应用会覆盖写入结果的后续 GET。
6. 本地 PATCH 成功时，只有其写入代次仍为最新，才用完整 PATCH Session 响应替换列表项并确认该代次；较早 PATCH 响应不得覆盖较新的本地写入或事件刷新。旧代次 PATCH 成功时还必须推进 wanted generation 并保持 dirty，不能因后发写入曾确认 clean 就视为已经收敛；发起/响应顺序都不能证明服务端提交顺序。PATCH 失败的乐观回滚只能在该写入仍是最新时应用。所有本地写入结束后，如仍有未确认代次，则顺序 GET 直到最新代次成功；即使没有 session.updated 回推，两次 PATCH 反序且都成功也必须通过完整 GET 收敛。`saveLastLocation` 虽忽略响应，仍必须通知代次协调器写入完成/失败。
7. `WorkspaceManager.enable` 在设为当前 workspace 后启动非阻塞 refresh 并捕获错误；`activate` 复用同 sid worker，避免双 GET。`onResync` 与 `onOpen.reconnected` 先 invalidate，再执行原 `resyncConversation` 消息恢复；W.03.05 已有事件顺序和消息语义保持不变。
8. GET 成功只整项替换已在列表中的 Session；完整对象包含的 optional 字段缺省表示服务端当前值为空/已清除。`updated_at` 相同或倒退均不影响代次判断；应用既有 Session 排序规则，因此 last_location 更新若服务端更新了 updated_at，按现有排序重新定位。loadList 请求开始时记录已知 sid 的代次；整页响应对请求后已失效或已本地写入的 sid 保留现有项，不以旧页覆盖。若该 sid 刚随页进入列表且其元数据仍 dirty，按本叶合并 worker 补取；仍不因单项 GET 伪造列表项。
9. dispose 后迟到的 GET/PATCH 结果不得写入 state 或启动后续 GET；已返回给调用方的 Promise 按原请求结果 resolve/reject。dispose 后再调用 refresh，拒绝普通 Error，不新增协议错误码。

## 7. 不变量

- 任意 `session.updated`（包含混合已知字段事件）最终触发一次覆盖最新失效代次的完整回取。
- 同一 sid 不会并发重复 GET；旧代次 GET/PATCH 响应或回滚永不覆盖新代次状态。
- 等待共享 refresh 的调用方只在最新 wanted generation 成功后 resolve；最新 GET 失败时 Promise reject、数据保留、dirty 保留。
- 本地 PATCH 在途时不会以旧 GET 覆盖本地结果；所有网络调用使用现有 `RestClient`，测试不访问网络。

## 8. 错误处理

- 最新代次 GET 失败：显式 refresh Promise reject 原错误；已有会话保留且 dirty。事件回调启动的刷新捕获拒绝，不抛异步未处理 rejection。
- 会话已删除或不在列表：不创建伪造列表项；404 按既有会话路由规则交由调用方处理。
- store 已 dispose 后请求返回：忽略状态写入及重试；dispose 后新的 refresh 以普通 Error 拒绝。

## 9. 性能与资源

按 sid 合并请求，不同 sid 并发；无周期轮询和新定时器。仅记录尚未成功同步的代次，所有本地写入完成后 worker 才为较新失效代次补取。

## 10. 验收标准

1. 六字段更新后收到 timestamp-only `session.updated`，完整 GET 更新列表项六字段，包括模型覆盖清除、强度表整体替换和 last_location。
2. 带 title/pinned/activeGraphID 的混合事件也触发完整 GET；事件省略字段不被解释为清除。
3. 同 sid 请求期间多条更新只并发一个 GET；旧响应被丢弃，refresh 调用方等到最终代次结果才 resolve。
4. GET 失败后数据保留、dirty 保留且显式 Promise reject；resync/reconnect/重新启用/显式 refresh 可再次成功；事件入口无未处理拒绝。
5. 本地 PATCH 和在途 GET 交错时，旧 GET、旧 PATCH 响应和旧乐观回滚均不能覆盖新状态；两次 PATCH 反序且都成功、没有 SSE 回推时，最后写入结束后仍触发合并 GET 读取最终值，等待的共享 refresh 在该最终代次成功后才返回。
6. enable 与 activate 同时请求同 sid 时只发一个 GET；resync/reconnect 先刷新元数据且继续原消息恢复。
7. 不同 sid 可并行；列表外 Session 不插入；dispose 后迟到结果不写入；相同或倒退 updated_at 不影响新旧判定；排序遵循现有 updatedAt 规则。

### 实施卡

- 要建 / 要改的文件：`web/src/state/sessionStore.ts`、`web/src/state/sessionStore.test.ts`、`web/src/state/workspace.ts`、`web/src/state/workspace.test.ts`。
- 不许碰的文件：`web/src/lib/protocol/`、`web/src/lib/protocol/generated/`、`web/src/routes/`、`web/src/canvas/`、`web/src/ops/`、其他包的实现文件；不修改 W.03.05 设计文档，本独立叶授权以上四个产品/测试文件中的兼容增量。
- 函数签名：按本叶 §4；`SessionIngest` 只增加两个指定元数据入口；不改 eventRouter 与其夹具。
- 测试用例：
  - `W0307-T1 session.updated 回取完整会话`：分别用仅 updated_at 与带 title 的事件触发完整 Session 替换，检查六字段及缺省 optional 字段。
  - `W0307-T2 混合事件仍回取`：title/pinned/activeGraphID 混合事件后由完整 GET 覆盖本地项。
  - `W0307-T3 请求合并与过期响应`：同 sid 只并发一个 GET；invalidate 后 refresh 共享 worker Promise，旧结果丢弃；调用方仅在最终代次 GET 成功后 resolve。
  - `W0307-T4 失败保留并恢复`：最新 GET reject 时旧值和 dirty 保留、显式 Promise reject、事件入口无未处理拒绝；resync 后成功刷新。
  - `W0307-T5 重连与重新启用`：onResync、reconnected、enable 补取完整 Session，activate 与 enable 同 sid 复用请求且保留消息恢复。
  - `W0307-T6 本地写入和生命周期`：覆盖 optimistic、attachGraph、saveLastLocation 的 PATCH/GET 交错、旧响应/回滚保护、loadList 迟到页保护、多个 sid 并行、列表外 Session 不插入、dispose 后结果不写入及排序规则；新增A先发/B后发、B先成功/A后成功且无SSE回推的受控Promise场景，断言旧成功响应不写本地、所有写入完成后仅一个GET取得最终值。等待中的共享refresh仅返回该最新代次结果，不因临时clean值提前resolve。
- 允许使用的依赖：现有 `RestClient`、`StreamClient`、`zustand` 与测试工具；不新增依赖。
- 禁止事项：`G.02.05` 全部；不修改生成类型，不按 `updated_at` 判响应新旧，不调用真实模型或外网。
- 完成标志：`G.14` 全部条件；`go run ./tools/relay check W.03.07` 全部通过。

## 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-12-09 | 新建已审叶，固定按 sid 的最新代次刷新、共享 Promise、失败/销毁语义、本地 PATCH 竞态和最小测试白名单 | P.09 K461；W.03.05 冻结后的会话元数据同步缺口 |
| 2026-12-09 | 评审补足旧代次PATCH成功后再失效的规则与T6反序双成功回归，白名单及协议不变；实施方通过K465返工 | P.09 K465；不能仅靠发起/响应顺序推断服务端最终提交值 |
| 2026-12-09 | 状态改为冻结，登记代码合并提交 `4ffc9ea` | `m1-session-metadata` 重基后 O.02 全部适用项 EXIT=0；交叉评审10/0/0；按G.02.06-R21 |
