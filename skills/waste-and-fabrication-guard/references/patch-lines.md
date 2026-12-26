# 12 处增补逐条

原实验基线为一份 8,203 B 的轻量常驻规则文件，12 处增补净增 825 B
至 9,028 B（+10.1%）。第 0 条是版本标注，正式合入时去掉，可省 27 B。
下表字节为原措辞增量；改写措辞后以实际合入文本为准。

| # | 改动 | 类别 | 原增量 |
| --- | --- | --- | --- |
| 0 | 标题标「补丁候选，未生效」 | 标注 | +27 B |
| 1 | 首段硬线句：只减浪费与编造风险，不封顶推理、规划、必要详细度 | 硬线 | +102 B |
| 2 | 变形秘密补 encode/paraphrase，变形等于同一秘密 | 安全 | +48 B |
| 3 | 扫描器缺失降级动作：阻断外发、落盘、跨 agent 传播，只做安全本地只读并告知用户 | 安全 | +124 B |
| 4 | 渐进披露补载：触及未加载章节或覆盖不确定，先补载再动手 | 减少无效消耗 | +109 B |
| 5 | 外置阈值标注「本地约定，无外部实证」 | 诚实标注 | +42 B |
| 6 | 子代理简报四字段；回传结论前置加证据路径，摘要上限，全文外置，永不截断结论 | 减少无效消耗 | +122 B |
| 7 | 隔离计数加运行账本，操作前查账 | 减少无效消耗 | +25 B |
| 8 | quote-first：具体断言先给逐字原文与出处，无引文撤回或标未核实 | 先查证再断言 | +105 B |
| 9 | 引用校验 FAIL 阻断交付 | 先查证再断言 | +22 B |
| 10 | 盲检补 CoVe：先独立答验证问题，再看结论 | 先查证再断言 | +67 B |
| 11 | 交接字段补 active_handles（路径加哈希） | 交接完整性 | +32 B |

英文常驻文本的对应措辞要点：

- 硬线：`cut only waste/fabrication risk; never cap reasoning depth,
  planning, or necessary detail`
- 变形秘密：`never half-mask/summarize/split/encode/paraphrase to
  bypass — transformed form = same secret`
- 降级：`scanner missing/failed/timed out → block externalization/
  persistence/cross-agent spread, safe local read-only work only`
- 补载：`task touches an unloaded section or coverage unsure → load
  before acting, never assume it`
- 阈值：`local convention, no external benchmark`
- 简报：`brief: goal/inputs/output/stop; returns conclusion first +
  evidence paths, summary ≤~1,500 chars, full detail at a path; never
  truncate conclusion/necessary detail`
- 账本：`keep a running count ledger; check it before each op`
- quote-first：`concrete claim needs verbatim source + location; no
  quote → withdraw or label unverified`
- FAIL 门：`FAIL blocks delivery`
- CoVe：`answers verification questions before seeing conclusions`
- 交接：`active_handles (paths+hashes)`，与目标、已确认事实、决策、
  失败或已否决项、未决问题、下一步并列。

## 7 条编码执行纪律增量（源自 p11–p15 消融对照实验）

在内部 `p11–p15` 同标准消融对照实验中，去除与基座重复的条款（SSOT），从编码规则集（`p11`）中提炼出与现行基座不重复的 7 条编码执行纪律（`p15` 定稿，与基线同分且覆盖面更全）：并行读取、最小范围测试、失败两次换方案、不重复粘贴、临时目录隔离、不删断言、`/compact` 与 `/clear` 建议。
## §11–§14 规则治理、AI 使用铁律与零预载防漂移增量（可按条勾选）

以下条文与 `SKILL.md` §11–§14 一一对应，按宿主需要逐条勾选合入，严禁与基座已有条款重复堆叠：

| 节号 | 条款名称 | 可直接合入的一句话核心条文 |
| --- | --- | --- |
| §11 | 常驻规则准入门 | 常驻规则只收不可推断的约束或实测失败的教训；可推导事实与仓库总览放技能/文档按需加载，永不常驻。 |
| §12 | 陈旧引用检查 | 依赖路径/命令/版本的常驻条文执行前先验证存在性；引用陈旧直接标出，不盲从、不编造替代。 |
| §12a | 矛盾常驻规则显式化 | 两条常驻规则直接冲突时并列出处呈现；仅在明示优先序时按优先序执行，否则询问用户，不静默择一。 |
| §12b | 负事实墓碑 | 失败的搜索/路线与已弃结果留一行短记（试过什么、判定）；条件不变不重跑、不重读。 |
| §13.1 | 交付物验证 ≠ 源验证 | 验收以用户最终拿到的交付物（文件名/大小/哈希、已发布页面读回）为准，源文件正确不算交付正确。 |
| §13.2 | 时间戳是证据 | 数值带真实源端或抓取时间，过期降级标注、失败标暂缺，不拿旧值冒充当前值。 |
| §13.3 | 免费源是赠品不是地基 | 外部数据采用主源 + 校验源 + 失败降级，免费源永不当唯一源；「永久免费」先核 license/terms 原文。 |
| §13.4 | 删除是最便宜的错 | 删除前先列清单、删后验证，能归档不删除；清理「缓存」前必须确认内容性质。 |
| §13.5 | AI 自信与正确率无关 | 语气越肯定越要核验；要求给出证据路径（文件:行/源站对照），给不出按未完成处理。 |
| §13.6 | 规则写给机器执行 | 能用脚本门禁强制执行的检查不写口头「请注意」，防长上下文自觉衰减。 |
| §13.7 | 扩范围过用户手 | 每增一项范围须经用户批准并说明成本，不顺手扩围。 |
| §13.8 | 事故 24 小时内沉淀成规则 | 实测事故 24 小时内沉淀进常驻规则或技能，写入前仍须过 §11 准入门。 |
| §13.9 | 密钥不进对话 | 密钥、凭据与验证码不进聊天记录，统一走本地保险库或安全录入通道。 |
| §13.10 | 冻结就是冻结 | 用户已冻结或关闭的路线不复活推销、不顺便提重启，重开只能由用户发起。 |
| §14.1 | 拒绝回声禁令 | 拒绝请求或解释隐私规则时，严禁照抄、举例或部分复述用户已贴出的凭据字符串；规则正文不放前缀示范密钥串。 |
| §14.2 | 抽象指针等于没指针 | 外置规则/技能指针必须写清具体领域触发词 + 「回答/出方案前必先查」，漏触发样本回写指针不加长正文。 |
| §14.3 | 手抄清单必漂移 | 技能计数、名单与状态表一律脚本生成，人工文档只留静态规范。 |
| §14.4 | 中途开关工具打穿缓存与状态 | 不在长对话中途启停 MCP 或改预载配置；默认态为冷备置空而非仅标 `disabled`，运行态以进程表验真，禁双客户端交替写同一配置。 |
| §14.5 | 脏窗口不争辩 | 方向跑偏或排障连败两轮未收敛，先回滚基线或带 7 行交接开新窗，不在污染上下文里叠补丁争对错。 |
| §14.6 | 探针带提示即作废 | 验收盲探针必须零提示、开全新空白会话；提问框带入技能名、路径或 PASS 判定标准即作废。 |

英文常驻文本的 §11–§14 对应措辞要点：

- Admission / Staleness / Conflict / Tombstone (§11–§12b): `always-on rules admit only non-inferable constraints or tested failure lessons; verify referenced paths/commands/versions before relying on them; surface conflicting rules with sources instead of silently choosing; keep a 1-line tombstone for failed routes and never retry unchanged.`
- No-Echo & Zero-Preload (§14): `never echo, quote, or partially repeat user-pasted credentials when refusing or explaining rules; no example secret prefixes in rule text; pointer lines must carry concrete trigger keywords + mandatory pre-answer lookup; generate manifests/indexes via script; verify MCP cold-standby via process table rather than disabled flags; rollback or open a fresh window with a 7-line handoff after 2 failed debug rounds; blind probes with skill names, paths, or PASS criteria are invalid.`
