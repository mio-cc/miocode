# C.06.02 运行事件目录

| 项 | 内容 |
|---|---|
| 编号 | C.06.02 |
| 类型 | 实施 |
| 上级 | C.06 事件 |
| 下级 | 无 |
| 状态 | 冻结 |
| 素材 | 引14；P.09 K279（⑥c 前置契约修复） |
| 最后修改 | 2026-12-05 |

## 1. 职责
运行流的全部事件。名字、级别、数据字段以本表为准；实现时生成常量（`gen.EvNodeState` 等）。

## 2. 运行级
| kind | 级别 | data | 产生方 |
|---|---|---|---|
| `run.created` | P | `snapshot_ref, graph_id, branch, graph_version, registry_hash, inputs_ref, budget` | run |
| `run.status` | P | `from, to, cause, at_safepoint?, cost?` — `to` 取值见 `C.07` §2 | run |
| `run.cancel_requested` | P | `by, reason: user\|estop\|budget\|timeout` | run（v0.5 新增：请求取消到全部节点停下之间，前端据此显示"正在取消"） |
| `run.graph_swapped` | P | `from_version, to_version, op_ids, scope_path, at_round?, source: user\|model` | run（安全点） |
| `engine.illegal_transition` | P | `from, to, cause, loc?` | 内核（状态机拒绝了一次转换，告警用，`C.07`） |

## 3. 节点级（都带 `loc`）
| kind | 级别 | data | 说明 |
|---|---|---|---|
| `node.state` | P | `from, to, attempt, cause` + 按 `to` 附加的字段（下表） | **唯一的节点状态事件** |
| `node.progress` | S | `pct?, note?, sub?` | 进度、"第 2 / 5 轮" |
| `node.chunk` | E | `port, delta` | 流式输出片段 |
| `node.input` | P | `port, value_ref` | 节点详情 |
| `node.output` | P | `port, value_ref, partial` | 节点详情、下游就绪判定 |
| `node.throttled` | S | `pool, waiting` | 在资源池排队 |
| `node.log` | P（info 及以上） | `level, msg, kv` | 监控页日志 |

`node.state` 按 `to` 附加的字段：
| to | 附加字段 |
|---|---|
| `queued` | `cause: ready\|retry\|resume\|manual_retry`；`retry` 时带 `error, idem_key, backoff_ms` |
| `running` | `inputs_ref` |
| `waiting` | `approval_id, reason` |
| `done` | `outputs_ref, active_outs?`（分支、人工被激活的出口），`cost: {tokens, cost_micros}`，`partial?` |
| `cached` | `outputs_ref, cache_key` |
| `failed` | `error: {class, code, message, retryable}`（`class` 见 `C.11` §4） |
| `cancelled` | `cause: user\|estop\|k_of_n_satisfied\|first_satisfied\|timeout\|budget\|upstream_failed` |
| `skipped` | `cause: inactive_edge\|upstream_skipped` |

`upstream_failed` 表示运行内出现未处理失败后，按 `C.07-R7` 收束其余未终结节点；不是用户取消、超时或新运行状态。仅增加此 cancelled 原因，`run.cancel_requested.reason` 仍保留 §2 的四项，不为失败收束伪造用户取消请求。已有六个原因不变，未知原因仍由 schema 拒绝。按 `C.01` §5.2 将 `run-event.schema.json` 次版本从 1.0 升为 1.1（K279）。

## 4. 控制流
| kind | 级别 | data |
|---|---|---|
| `loop.round` | P | `round, max, exit?, carry_ref` |
| `checkpoint.saved` | P | `scope_path, round?, ref` |
| `ledger.changed` | P | `store, path, version, by` |

## 5. 模型、工具、上下文
| kind | 级别 | data |
|---|---|---|
| `llm.call` | P | `pool, provider, model, usage: {in, out, cached}, cost_micros, latency_ms, req_ref, resp_ref, strategy: native_schema\|tool_call\|text_repair\|text` |
| `llm.fallback` | P | `kind?: strategy\|target`；`strategy`（或缺省）：`from_strategy, to_strategy, reason`；`target`：`from: {provider, model}, to: {provider, model}, reason` |
| `tool.intent` | P | `tool, risk, idem_key, req_ref` — **调用前**落库（INV-14） |
| `tool.call` | P | `tool, risk, idem_key, queued_ms, latency_ms, req_ref, result_ref, taint, status: ok\|error\|denied\|deduplicated` |
| `ctx.assembled` | P | `sections: [{name, tokens, source}], dropped: [], budget_tokens` |
| `prompt.rendered` | P | `segments: [{name, tokens, cache_break}], ref` |

`tool.intent` 是 v0.5 新增：旧文档只说"调用前先落意图事件"，没有给事件名。

### 5.1 工具调用记录的运行适配（K279）

`E.11.01` 的内部 `CallRecord` 不是线协议，运行层 `E.16.01` 必须显式映射：`succeeded → ok`、`deduplicated → deduplicated`、`failed` 且错误类别为 `auth_denied → denied`、其余 `failed → error`；未知内部状态拒绝，不静默记成功。事件四个状态不改，不接受 `succeeded` / `failed`。

`req_ref`、`result_ref` 均保持必填。失败或拒绝的调用若没有结果引用，运行适配器先将脱敏错误内容写入工作区，再记录真实的 `result_ref`；错误内容至少可区分失败类别/错误码，不含密钥、请求正文或外部错误原文。不能用空串、构造的哈希、请求引用或成功结果冒充。写入工作区或事件失败必须可见并阻止结果发布，不声明该记录已成功。`E.11.01` 的取消后收尾规则保持；状态映射、引用确实可读、取消后账本与恰一次记录在 `E.16.01` / `E.16.06` 联测，此契约叶子仅验格式。


### 5.2 模型调用策略与故障转移（K285）

`llm.call.strategy` 的 `text` 表示无 Output、无工具、只接受纯文本终态的调用（如 `E.14.03` 内部摘要）；`text_repair` 仍只表示从文本找 JSON 再修复。`llm.fallback` 用 `kind` 区分输出策略降级（`strategy`，`E.10.06`）与换提供方（`target`，`E.10.09`）；缺少 `kind` 的旧数据按 `strategy` 读，新写入方必须写 `kind`；`target` 不得带 `from_strategy` / `to_strategy`，`strategy` 不得带 `from` / `to`。事件种类仍 39 个；按 `C.01` §5.2 将 `run-event.schema.json` 次版本从 1.1 升为 1.2。

## 6. 编排者
| kind | 级别 | data |
|---|---|---|
| `orch.started` | P | `orch_path, mode: design\|runtime\|post_run` |
| `orch.tool_call` | E | `tool, target_node?, ok` — 驱动画布上的 AI 光标 |
| `orch.expanded` | P | `patch_id, patch_ref, subgraph_ref, graph_version_before, graph_version_after` — **回放时据此复现，不再调用模型**（INV-13） |
| `orch.finished` | P | `result: patch\|proposal\|none, stats` |

## 7. 授权、审批、升级、预算、急停
| kind | 级别 | data |
|---|---|---|
| `approval.requested` | P | `approval_id, kind: tool\|run\|elevation\|taint\|budget\|human_node, summary, detail_ref, options` |
| `approval.resolved` | P | `approval_id, outcome: approved\|rejected\|expired\|cancelled\|<人工节点自定义出口>, scope: once\|always, note?, value_ref?` |
| `escalation.raised` | P | `escalation_id, kind, severity, question, options, merge_key` |
| `escalation.merged` | P | `escalation_id, into, count` |
| `escalation.routed` | P | `escalation_id, to_path` |
| `escalation.resolved` | P | `escalation_id, outcome` |
| `budget.charged` | P | `scope_path, tokens, cost_micros` |
| `budget.warn` | P | `scope_path, ratio: 0.5\|0.8\|1.0` |
| `budget.exceeded` | P | `scope_path` |
| `estop.triggered` | P | `scope: global\|run` |
| `estop.released` | P | `scope` — actor 必须是 user（INV-10） |
| `brief.updated` | P | `goal_id, status, conclusion, criteria_check, cost, superseded` |

改动说明：`approval.requested.kind` 里旧的 `approval` 改为更明确的 `tool`（工具调用需要审批）和 `run`（启动运行需要审批）；`approval.resolved.scope` 的 `forever` 改为 `always`（界面文案"以后都允许"）。图结构修改需要审核时走提议，不走审批（`C.08`）。

## 8. 只广播
| kind | 频率 | data |
|---|---|---|
| `edge.flow` | 每次数据通过 | `edge_id` — 画布上的光点动画 |
| `pool.usage` | 每秒 1 次 | `pools: [{name, used, cap, queued}]` |

本节的事件都是 E 级。`resync` 不是事件，是控制帧（`C.06.01` §4，`P.09` K86）；`engine.illegal_transition` 要落库，放在 §2（`P.09` K227）。

## 9. 前端去向（实现参考 `W.04.02`、`W.06.15`）
| 事件 | 去向 |
|---|---|
| `node.state`、`node.progress`、`edge.flow`、`node.throttled`、`pool.usage` | 高频：按帧合并后直接画到画布，不进 React |
| `run.*`、`approval.*`、`escalation.*`、`brief.updated`、`estop.*`、`budget.warn` | 低频：进状态 store，驱动顶部条、审批卡片、提示 |
| `node.log`、`llm.call`、`tool.*`、`ctx.assembled`、`prompt.rendered` | 写进监控页和节点详情，大内容按需加载 |

## 10. 验收标准
1. `run-event.schema.json` 的 `kind` 枚举与本文 §2–§8 完全一致（脚本比对）。
2. 每个事件至少一个示例，写成测试向量 `schema/examples/run_event_vectors.json`（见实施卡；`P.09` K227 改为向量时这里漏改，K231）。

### 实施卡
- 要建 / 要改的文件：`schema/run-event.schema.json`、`schema/examples/run_event_vectors.json`、`tools/schemacheck/run_event_test.go`
- 向量格式：数组，每项 `{name, event, valid, error_at?}`，`error_at` 是 `valid` 为 false 时期望的报错位置；文件名以 `_vectors.json` 结尾，不登记示例清单（`C.01-R22`）。`event` 是完整事件，按 `run-event.schema.json` 校验。
- 不许碰的文件：`gen/`、`engine/`、`internal/`、`web/`、`cmd/`、`tools/relay/`、`tools/build/`
- 本次 R21 修复范围：保留原文件与原用例，仅追加 cancelled 原因及 schema 次版本、追加正反测试向量和独立断言。不得手改生成物；执行 `go run ./tools/gen` 检查生成一致（本次条件枚举不改变 Go / TS 的 `DataNodeState.Cause` 任意 JSON 类型），如出现未在白名单内的输出差异，停下上报，不扩大范围。
- 本次 R21 修复范围（K285）：保留原文件与 T1–T4 原用例，仅追加 strategy 枚举值、`llm.fallback` 的 `kind` 条件分支与正反向量；`gen/types.go`、`web/src/lib/protocol/generated/` 只能由 `go run ./tools/gen` 重新生成，不得手改；不改 `engine/` 的产生方（运行适配在 `E.16.01`），不新增事件名。生成输出出现白名单外差异时停下上报。
  - 本次修复的生成物与前端别名逐个列出（Q2 答复，`G.02.06-R24` ④）：`gen/types.go`、`web/src/lib/protocol/generated/types.ts`、`web/src/lib/protocol/generated/wire.ts`，只能由 `go run ./tools/gen` 生成，重跑须为“改了 0 个”；`web/src/lib/protocol/types.ts` 只许追加 `DataLlmFallbackFrom`、`DataLlmFallbackTo` 两个 `FromWire<gen.…>` 别名，不改、不删、不重排其他别名，不动 `mapping.test.ts`（`W0403-T9` 不放宽），别名单独一个提交。不改成 `$ref` 共用类型。`relay check C.06.02` 的 ①② 只因这 3 个生成物、`types.ts` 和派单文件 `沟通.md` 报错时，不算失败；⑦ 须通过。
- 测试用例：
  - `C0602-T1 事件名单`：`kind` 枚举恰好是 §2–§8 的 39 个，每个的级别（P / S / E）与表一致（名单和级别写在测试里）
  - `C0602-T2 事件向量`：每个 kind 至少一个合法事件；反例至少有：缺必填字段、`data` 多出字段、E 级 `seq` 不为 0、P 级 `seq` 为 0、`node.state` 的 `to` 不在 `NodeState`、`run.status` 的 `to` 不在 `RunStatus`、`*_ref` 不是 `ws://` 引用；合法的都通过，不合法的在 `error_at` 下报错
  - `C0602-T3 失败收束原因`：旧六种 cancelled 原因仍合法，新增 upstream_failed 合法，未知值及在 queued/skipped 使用该值被拒绝；run.cancel_requested 仍仅接受四种原 reason，不能写 upstream_failed；schema 次版本恰为 1.2（K285 起；K279 时为 1.1），39 个事件种类不变。
  - `C0602-T4 工具记录完整性`：tool.call 四种线协议状态均接受真实格式的 req_ref/result_ref；内部 succeeded/failed、未知状态、缺任一引用、空或非法引用均被拒绝；原测试向量不得删除或放宽。
  - `C0602-T5 策略与故障转移`（K285）：`llm.call` 四种 strategy 均合法、未知值拒绝；`llm.fallback` 旧形状（无 kind）、`kind=strategy`、`kind=target` 合法；未知 kind、target 混填 strategy 字段、strategy 混填 from/to、target 缺 provider/model 均在 `error_at` 下拒绝；schema 次版本恰为 1.2。`C0602-T3` 的次版本断言随本次改为 1.2，其余断言不变，不视为放宽。
- 在其他叶子跑的测试用例（不算本叶子的完成条件）：运行层实际状态映射、错误结果脱敏写入、存储失败、取消后收尾和恰一次事件由 `E.16.01` / `E.16.06` 实施卡接收。本叶不实现工具调用或运行逻辑。
- 允许使用的依赖：标准库、`github.com/santhosh-tekuri/jsonschema/v6`、`github.com/goccy/go-yaml`（`G.10` 已登记，`C.01` 加进 `go.mod`）
- 禁止事项：`G.02.05-R1`、`R2`
- 完成标志：本次独立修复执行完整 `go run ./tools/relay check C.06.02`（①–⑦，不用 `--no-build`）及 `O.02` / `G.08` 合并前门禁；由非实施者独立验证并评审，无未处理问题后才由验证者合并；之前不标交付完成或冻结。

## 变更记录
| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-11-23 | 旧称"运行页"统一为"监控页"（右侧栏第三个标签，`U.09.07`） | `P.09` K77 |
| 2026-11-23 | 第 4 片（`m0-contract-3`）开工前复查：`engine.illegal_transition` 是 P 级，移到 §2；`resync` 是控制帧，从 §8 去掉；写明 §8 都是 E 级；实施卡按 `G.02.06-R24` 重写；状态改为"已审" | `P.09` K227 |
| 2026-11-23 | §10 验收 2 的示例位置改为向量文件，与实施卡一致 | `P.09` K231 |
| 2026-11-23 | 状态改为"冻结"：第 4 片（`m0-contract-3`）squash 合并进代码仓库 `main`，提交 `08f30f9eb52fa2a1b3d494eab0381c4b72313848`（`G.02.06-R21`、`R23`） | 整片验证通过；整片评审 9 条，`C.10` 一条不符合（会话挂载点没有约束 `anchor` 为 `session`）已返工并复核；按 `G.08-R3` 由验证者合并 |
| 2026-12-04 | 按 R21 重开为已审：兼容新增失败收束原因、次版本升至 1.1；保留工具事件状态/必填引用，明确运行适配并增加两组正反例 | `P.09` K279；用户确认继续 ⑥c，验收与冻结待正式执行 |
| 2026-12-04 | 再冻结：独立验证者 squash 合并并核实远端 `f959c77bb10cdcc718f57e6db58fd81d39ed3ca7`；完整七项、补充门禁与8条独立评审通过 | `G.02.06-R21`；只覆盖本次契约修复，运行联测仍待实施 |
| 2026-12-04 | 按 R21 重开为已审：`llm.call.strategy` 加 `text`，`llm.fallback` 加 `kind: strategy\|target`，次版本升至 1.2；新增 C0602-T5，T3 版本断言同步 | `P.09` K285 |
| 2026-12-04 | 补登 K285 修复范围：逐个写出 3 个生成物与 `types.ts` 两个别名的限定，写明 `沟通.md` 不计入；状态仍为已审，待 B2 独立验证合并后冻结 | 沟通.md Q2 答复 |
| 2026-12-05 | 状态改为"冻结"：K285 修复（`llm.call` 加 `text`、`llm.fallback` 加 `kind`，schema 1.2）squash 合并进代码仓库 `main`，提交 `51b0db9e162589b84eb2dfda6fbb98f37af67bca` | `G.02.06-R21`；独立验证通过后按 `G.08-R3` 由验证者合并 |
