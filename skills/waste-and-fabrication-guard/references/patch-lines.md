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
