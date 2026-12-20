# agent-context-engineering 本地工具接口契约（CONTRACT）

> **文档定位**：本文件落实 `SKILL.md` 第 5 步的**契约外置原则**。工具入参、返回值、错误码、权限边界、fail-closed 行为与自动化回归测试清单统一维护于此，**不塞入常驻 `AGENTS.md` 或 `SKILL.md`**，避免常驻上下文反向膨胀。

---

## 0. 全局安全与架构铁律

1. **两张成绩单原则**：`SKILL.md` 规范通过不等于本地工具实现通过。必须分别验收「规则完整性」与「工具实测指标（漏报率、误报率、哈希校验、权限拦截）」。未实现的能力必须如实标记 `[TODO: 待接入]`，不得宣称已具备执行能力。
2. **三层安全底座不可替代**：
   * **SHA-256（64 位十六进制 / 256 bit）**：验证 Payload 与受信任 Manifest 的内容一致性（不等同于来源真实性认证）。
   * **独立权限保护**：保护 Manifest 元数据可信度，普通 Artifact 写入操作不得覆盖已提交的 Manifest。
   * **运行时中间件**：保护数据流边界，不得以模型提示词自觉替代运行时强制拦截。
3. **宿主平台能力边界**：对于已由宿主平台直接注入模型上下文的用户消息、系统指令或宿主工具定义，标记为 `HOST-CONTROLLED / PRE-INGRESS UNPROTECTED`，从首个可控运行时边界限制后续传播。
4. **整值脱敏与 Fail-Closed**：命中受保护敏感信息时，将完整敏感值或敏感路径整体替换为 `[REDACTED:<TYPE>]`，严禁保留任何首尾字符或残片；边界不明时整项阻断；扫描器故障、超时或未接入时一律拒绝放行（fail-closed），在模型上下文之外的受限本地隔离区处理，不得通过摘要、改写或拆分绕过；无关普通任务可继续。
5. **扫描器自身防泄露**：扫描器的日志、异常堆栈、调试输出、测试失败输出及监控指标**严禁**记录敏感值、凭据片段或未经授权的私密路径；仅记录检测类型、规则标识、执行状态与非敏感事件 ID，且扫描器自身输出同样须过隐私闸门。

---

## 1. 统一错误码契约

所有本地工具返回统一结构：

```json
{
  "ok": false,
  "error_code": "ERR_PRIVACY_BLOCKED",
  "message": "面向调用方的非敏感错误摘要（不含任何敏感值或私密路径）",
  "retryable": false
}
```

| 错误码 | 含义 | 默认行为 |
| :--- | :--- | :--- |
| `ERR_PRIVACY_BLOCKED` | 命中受保护敏感信息且边界不明或禁止传播 | 整项阻断，fail-closed |
| `ERR_SCANNER_UNAVAILABLE` | 扫描器未接入、超时、崩溃或规范化失败 | 拒绝放行，隔离于模型上下文之外 |
| `ERR_BUDGET_EXCEEDED` | 写入 `core_set` 后超出 `2,500 tokens` 或检索超预算 | 拒绝写入 / 拒绝无上限读取 |
| `ERR_HASH_MISMATCH` | 流式全量 SHA-256 与 Manifest 不一致 | 拒绝使用，**禁止自动重算覆盖 Manifest** |
| `ERR_MANIFEST_PROTECTED` | 普通写路径尝试覆盖已提交的 Manifest | 拒绝写入并记安全审计事件 |
| `ERR_HANDLE_NOT_FOUND` | 短句柄或归档记录不存在/已过期撤销 | 返回缺失，禁止静默降级 |
| `ERR_EVIDENCE_REQUIRED` | `archival_write` 缺少非空 `evidence_handles[]` | 拒绝写入长期记忆 |
| `ERR_ISOLATION_REQUIRED` | 单任务累计操作将达第 4 次或文件数将达第 4 个 | 事前拦截，要求先切子代理隔离 |
| `ERR_ISOLATOR_UNAVAILABLE` | 子代理调度器不可用、启动失败或超时 | 暂停高风险任务，**禁止降级主窗直跑** |
| `ERR_READONLY_VIOLATION` | 子代理尝试写入正式配置、L2/L3 或执行不可逆操作 | 立即拦截并记权限违规事件 |
| `ERR_PRUNE_CORRESPONDENCE_FAILED` | `ctx_prune_outputs` 无法证明旧输出与 Artifact 对应关系 | 中止清理，**保留唯一原始副本** |

---

## 2. Phase 1：最小闭环（纯本地标准库、零第三方依赖、零外网）

### 2.1 运行时出入口隐私扫描中间件（`privacy_gate`）
* **部署位置**：作为 Agent Runtime 可控输入入口（文件读取、连接器/API/MCP 返回、工具输出、子代理回传）与所有输出/落盘出口（用户回复、L1/L2/L3、子代理输入、`trace_handle`）的前置强制中间件，**不得仅作为 `artifact_put` 的内部辅助函数**。
* **覆盖范围显式声明**：实现时必须通过配置或元数据声明实际支持的检测范围（常见凭据模式、可配置敏感正则、用户配置的敏感目录/私密路径规则、支持的编码规范化方式），不得宣称能识别任意秘密或任意路径。
* **接口签名**：
  * 输入：`payload_bytes: bytes`, `direction: "ingress" | "egress"`, `source_event_id: str`, `rule_version: str`
  * 输出（成功）：`{ "ok": true, "redacted_bytes": bytes, "redaction_status": "clean" | "redacted", "rule_version": str, "matched_types": ["API_KEY", ...] }`
  * 输出（阻断/故障）：`ERR_PRIVACY_BLOCKED` 或 `ERR_SCANNER_UNAVAILABLE`（`redacted_bytes` 不返回）。

### 2.2 `artifact_put` / `artifact_read`（内容寻址 L3 存储）
* **Payload 与 Manifest 分离存储**：
  * 哈希定义：`SHA-256 = SHA256(payload_bytes)`，计算对象为完成脱敏、编码和序列化后的**最终实际存储 Payload 字节序列**。
  * Manifest 独立保存：`{ "sha256": "<64hex>", "byte_size": int, "captured_at": "<ISO8601>", "redaction_status": "clean"|"redacted", "rule_version": str, "source_event_id": str }`；Manifest **不参与** Payload 自身哈希计算。
  * `byte_size` 必须为 Payload 实际**字节数**（非字符数）。
  * Manifest 受独立写入权限保护，普通写入操作无权覆盖已提交的 Manifest。
* **原子提交顺序**：
  1. 写入临时 Payload 文件；
  2. 完成脱敏、编码、序列化与完整 SHA-256 计算；
  3. 原子写入并校验 Manifest；
  4. 持久化完成后才发布短句柄 `art:<kind>:<short_id>@sha256:<8hex>`。中途任何一步失败均清理临时产物，**严禁暴露半成品句柄**。
* **`artifact_put` 接口**：
  * 输入：`kind: str`, `content: bytes`, `source_event_id: str`（已通过 `privacy_gate`）
  * 输出：`{ "ok": true, "handle": "art:<kind>:<short_id>@sha256:<8hex>", "sha256": "<64hex>", "byte_size": int, "summary": "<=120 tokens>" }`
* **`artifact_read` 接口**：
  * 输入：`handle: str`, `line_range?: [start, end]`, `regex?: str`, `max_tokens: int = 1200`（禁止无上限整文件读取）
  * 校验顺序：**必须先流式分块校验完整 Payload 的 SHA-256（256 bit）与 Manifest 一致**（校验过程中严禁将完整 Payload 回传模型上下文），通过后再执行行号定位、正则过滤与切片返回；哈希不匹配直接返回 `ERR_HASH_MISMATCH`，禁止自动重算覆盖。
  * 输出：`{ "ok": true, "handle_slice": "art:...@sha256:<8hex>#L<start>-L<end>", "content": str, "truncated": bool }`

### 2.3 `verify_references`（V2 确定性引用后检，零 LLM 成本）
* **适用范围**：正式交付物、非微小/生产级配置与代码改动、审计报告、写入长期记忆的持久条目。
* **接口签名**：
  * 输入：`claims: [{ "claim_id": str, "text": str, "literals": [str], "ref": "art:...#Lstart-Lend" | "path:Lstart-Lend" | null }]`
  * 机械校验项：
    1. 句柄存在性；
    2. 对应 Artifact 完整 SHA-256（64 位十六进制）校验一致；
    3. 切片行号有效，且 `literals`（数字/单位/日期/关键配置值）在对应脱敏切片中字面命中；
    4. 仅对输入的结构化 `claims` 列表或约定标记的事实性声明执行裸断言扫描（缺失 `ref` 标 `UNGROUNDED_CLAIM`）。
  * 输出：`{ "ok": bool, "summary_line": "V2 PASS (3/3 refs)" | "V2 FAIL (...)", "failures": [{ "claim_id": str, "reason": str }] }`
* **明确边界**：字面命中**不等于**语义支持（无法可靠识别涨跌反转、同比/环比混淆、忽略否定词）；自由文本的语义一致性留待 V3 Blind Critic 裁决。回复主窗仅输出单行摘要，严禁贴回原始校验命令日志。

### 2.4 `core_set`（L0 预算守卫）
* **接口签名**：
  * 输入：`slot: str`, `content: str`, `ttl_turns?: int`
  * 行为：写入前先淘汰已过期条目；估算写入后 L0 主动写入总占用（不含系统提示词、工具定义与 `AGENTS.md`），若 `> 2,500 tokens` 直接返回 `ERR_BUDGET_EXCEEDED` 拒写；内容须先过 `privacy_gate`。
  * 输出：`{ "ok": true, "l0_used_tokens": int, "l0_budget_tokens": 2500, "evicted_slots": [str] }`

### 2.5 Phase 1 自动化回归测试清单
- [ ] **隐私脱敏与阻断**：密钥原文、半打码变体、编码变体、边界不明整项阻断、fail-closed 拦截（扫描器异常/超时不放行）。
- [ ] **路径隐私**：已配置敏感目录路径识别、规范化后路径识别（如 `../`、大小写/分隔符归一）、无法确认边界时的安全阻断。
- [ ] **扫描器防自漏**：触发拦截与异常时，日志、异常堆栈、调试输出与测试失败信息中均不含敏感值或私密路径。
- [ ] **Payload/Manifest 完整性**：流式完整 64 位 SHA-256 校验通过后才切片（且全文不入主窗）；Manifest 独立写保护；篡改 Payload 后返回 `ERR_HASH_MISMATCH` 且不覆盖原 Manifest；防止用未脱敏原文哈希冒充脱敏 Payload 哈希。
- [ ] **原子提交**：模拟写临时文件或写 Manifest 中途失败，确认不暴露半成品句柄。
- [ ] **`core_set` 守卫**：过期条目自动淘汰；超 `2,500 tokens` 稳定返回 `ERR_BUDGET_EXCEEDED`。
- [ ] **V2 边界与语义陷阱**：缺失引用标 `UNGROUNDED_CLAIM`；引用错误拦截；针对「引用数字存在但结论方向反转」的用例，验证 `verify_references` 仅声明字面引用检查结果、不误宣称语义正确。

---

## 3. Phase 2：上下文稳态

### 3.1 `ctx_prune_outputs`（60% 软阈值，零 LLM 成本）
* **接口签名**：`ctx_prune_outputs(keep_last_turns: int = 3)`
* **先归档验真、后清理契约**：
  * 待清理输出尚无句柄（如未达 40 行/1,500 字符外置阈值）：须先过 `privacy_gate` 并调用 `artifact_put` 写入 L3，校验完整 SHA-256 通过后再替换主窗内容为 `[PRUNED -> art:xxx, summary]`。
  * 待清理输出已有旧句柄：**不得**拿未脱敏原始字节与脱敏 Payload 直接比对；须基于受控 `source_event_id` 与 Manifest 记录的同版本 `rule_version` 重新生成预期脱敏结果，核对内容对应关系并验证完整 SHA-256 一致。
  * 任何一步失败返回 `ERR_PRUNE_CORRESPONDENCE_FAILED`，**保留唯一原始副本**。
* **台账规则**：`ctx_prune_outputs` **不计入**压缩事件台账次数。

### 3.2 `ctx_compact`（75% 硬阈值或阶段切换）
* **接口签名**：`ctx_compact(reason: str)`
* **固定 Handoff Schema**（`failed_or_rejected` 为必填字段）：

```yaml
handoff_state:
  goal: ""
  confirmed_facts: [{claim: "", ref: ""}]
  decisions_made: []
  failed_or_rejected: []
  open_questions: []
  active_handles: []
  next_actions: []
```

* **台账规则（无 token 仪表时的临时降级方案）**：每成功执行一次 `ctx_compact` 计 1 次；累计 5 次触发压缩告警，累计 8 次触发换新会话。

### 3.3 `subagent_dispatch`（统一计数 + 默认只读）
* **接口签名**：`subagent_dispatch(task: str, input_handles: [str], output_schema: dict, max_steps: int = 8)`
* **事前检查与统一计数**：单任务下，轻量只读查询、探索、排障共用计数器（上限 3 次）；文件数单独计数（上限 3 个）。执行前检查：预计将触发第 4 次操作或第 4 个文件时，先拦截并强制走 `subagent_dispatch`。安全、生产配置与正式审计任务无条件隔离。
* **权限与归档**：子代理不继承主线程历史；默认只读，禁止修改正式配置、`AGENTS.md`、生产数据或直写正式 L2/L3；`trace_handle` 由主代理或受控调度器在通过 `privacy_gate` 后统一归档。
* **诚实降级**：调度器不可用、启动失败或超时时返回 `ERR_ISOLATOR_UNAVAILABLE`，暂停高风险任务，严禁假装隔离或降级为主窗直跑。

### 3.4 基础 Artifact 生命周期清理
* 支持按保留策略（TTL/容量上限）清理过期 L3 Artifact，以及敏感数据撤销（同步清理 Payload 与 Manifest，并使旧句柄返回 `ERR_HANDLE_NOT_FOUND`）。

### 3.5 Phase 2 自动化回归测试清单
- [ ] **Prune 归档验真**：未达外置阈值的旧输出先经隐私检查入 L3 并校验完整哈希后再清理；已有旧句柄按 `source_event_id` + 同版本脱敏规则验证对应关系；句柄指向其他内容或校验失败时保留唯一原始副本。
- [ ] **Isolate 统一边界**：3 文件允许主窗、第 4 文件事前隔离；3 次探索允许主窗、第 4 次探索事前隔离；2 次查询 + 2 次排障累计达第 4 次事前隔离。
- [ ] **只读与调度器故障**：子代理越权写正式配置或 L2/L3 被 `ERR_READONLY_VIOLATION` 拦截；调度器超时返回 `ERR_ISOLATOR_UNAVAILABLE` 且不降级主窗执行。
- [ ] **压缩防重踩**：`ctx_compact` 缺失 `failed_or_rejected` 校验不通过；压缩后能恢复历史失败路径；`ctx_prune_outputs` 不递增压缩台账计数。

---

## 4. Phase 3：长期记忆与盲检

### 4.1 `memory_search` & `archival_write`（SQLite FTS5）
* `memory_search(query: str, token_budget: int = 1500)`：强制 `token_budget <= 1500`，只返回摘要与有效句柄，不返大段原文。
* `archival_write(fact: str, tags: [str], evidence_handles: [str])`：强制 `evidence_handles` 非空且句柄经校验有效，否则返回 `ERR_EVIDENCE_REQUIRED`；写入前须过 `privacy_gate`。
* 权限撤销治理：支持按句柄或规则批量撤销已归档敏感条目并审计留痕。

### 4.2 V3 Blind Critic（高风险任务自动盲检）
* **输入隔离**：独立会话（条件允许时异构模型），仅传入 `{ "draft": str, "redacted_evidence_slices": [...], "acceptance_criteria": [...] }`，**严禁传入主代理 CoT**；评审输入、中间输出与 Trace 全部经过 `privacy_gate`。
* **输出 Schema**：逐条返回 `SUPPORTED | UNSUPPORTED | CONTRADICTED` 及需回源重读的句柄切片；承接 Phase 1 中「字面命中但语义反转」等语义陷阱的实际裁决验收。

---

## 5. 运行期 5 项核心观测指标

上线后持续采集并定期复盘：

1. **隐私扫描漏报率**（脱敏与阻断遗漏）
2. **隐私扫描误报率**（正常业务数据被误拦截）
3. **上下文压缩后任务状态恢复成功率**（含未重复踩 `failed_or_rejected` 比例）
4. **引用校验拦截效果**（V2 拦下的错误/裸断言占比）
5. **子代理权限违规拦截效果**（只读越权与非法落盘拦截次数）

> 辅助指标：主窗口有效上下文占比、V3 盲检驳回率。
