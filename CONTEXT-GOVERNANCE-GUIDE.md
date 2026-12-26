# 上下文与防幻觉治理导航（三技能分层搭配）

本文件是独立导航与通用提示词入口，**不随任何技能自动加载**，仅在设计、重构或审计 `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` 等常驻指令文件时供负责人或配置型 AI 查阅。

三份相关技能按环境与体量分层递进，**禁止无脑全量叠加**：

- [agent-context-engineering](./skills/agent-context-engineering/SKILL.md)：面向可控多代理工作区（自建或计划接入本地中间件/校验脚本的编排环境）的完整体系与 Phase 1–3 本地工具架构。
- [waste-and-fabrication-guard](./skills/waste-and-fabrication-guard/SKILL.md)：可按条勾选的常驻规则增量补丁与 7 条编码执行纪律，只减无效消耗与编造风险，不限制推理深度。
- [agy-cli-reliability-guard](./skills/agy-cli-reliability-guard/SKILL.md)：面向 `agy` 及半封闭终端 Coding CLI 的两层轻量化实战版（常驻核心 + 按需高风险护栏）。

---

## 一、三技能分层定位与互斥边界

| 技能 | 角色定位 | 适用环境 | 核心口径 | 互斥与禁装边界 |
| :--- | :--- | :--- | :--- | :--- |
| [agent-context-engineering](./skills/agent-context-engineering/SKILL.md) | 完整基座 + 工具链规范 | 可控多代理工作区（自建或计划接入 Phase 1–3 本地中间件/校验工具的环境） | L0 `<=2,500 tokens`；L1 60%/75%；外置 `>=40` 行或 `1,500` 字符；隔离 `>3` 文件或累计 `>=4` 次操作；双向出入口中间件、64 位 SHA-256、四层零预载、单向只读镜像与五类盲探针验收 | 不整包套到半封闭终端 Coding CLI（40 行与 3 次隔离会在日常读代码时死锁） |
| [waste-and-fabrication-guard](./skills/waste-and-fabrication-guard/SKILL.md) | 通用增量补丁包（按条勾选） | 任意 `AGENTS.md` 增量补强（可单独用于轻量 Agent，或按条去重合入上述基座） | 首段防限智硬线；变形秘密（含拆分/编码/转述）；渐进披露补载；quote-first；引用校验 FAIL 阻断；CoVe 盲检；7 条编码执行纪律、§11–§12b（准入/陈旧/矛盾显式化/负事实墓碑）、§13 AI 使用铁律、§14 零预载与防漂移增量 | **不是**日常任务临时加载用来省额度的技能（12 处增补净增 +825 B）；合入时必须去重，且阈值与日志落点服从基座 |
| [agy-cli-reliability-guard](./skills/agy-cli-reliability-guard/SKILL.md) | 终端 Coding CLI 两层实战基座 | Antigravity CLI（`agy`）、Claude Code、Codex 等终端编码 CLI | Layer 1 常驻约 1,200 非空白字符（~1–1.3K token/轮）；代码切片 ~200/300 行；命令外置 `>=150` 行或 `6,000` 字符（豁免 `git diff`）；熔断 2 次失败 / 5 次无增量；Layer 2 按需高风险护栏（`trigger: model_decision`） | **严禁整包覆盖**已启用 `agent-context-engineering` 的可控多代理主工作区 |

---

## 二、按环境选路由（三选一）

1. **路由 A：可控多代理工作区（具备或计划接入本地中间件/校验脚本的环境）**
   - **基座**：`agent-context-engineering`
   - **去重补丁**：从 `waste-and-fabrication-guard` 抽取防限智硬线、变形秘密（拆分/编码/转述）、渐进披露补载、quote-first、CoVe 盲检及不重复的编码执行纪律。
   - **不装**：不整包合入 `agy-cli-reliability-guard`。

2. **路由 B：终端 Coding CLI（如 `agy` / Claude Code / Codex）**
   - **基座**：`agy-cli-reliability-guard`（第一层常驻核心 + 第二层 `high-risk-guard.md` 按需护栏）
   - **去重补丁**：仅从 `waste-and-fabrication-guard` 抽取不冲突条目（如 quote-first、渐进披露补载、CoVe 盲检措辞）。`agy-cli-reliability-guard` 已内置并行只读、最小测试、失败 2 次换方案、禁删断言、`/compact` 与 `/clear` 分流，无需重复搬运 7 条编码执行纪律。
   - **不装**：不引入 `agent-context-engineering` 的 40 行外置与 3 次隔离口径。

3. **路由 C：通用轻量 Agent / 封闭对话宿主**
   - **采用**：仅取 `waste-and-fabrication-guard` 最小版（防限智硬线、隐私底线与失效降级、quote-first、引用校验 FAIL 阻断、7 条编码执行纪律）。
   - **不装**：不引入重型四层记忆预算或终端专属脚本。

---

## 三、口径冲突与单一事实来源（SSOT）速查

同一份 `AGENTS.md` 内不得同时存在两套打架口径。合入前逐项核对以下 5 处高发冲突点：

| 维度 | 路由 A（可控多代理 / 总纲基座） | 路由 B（`agy` / 终端 CLI 基座） | SSOT 收敛原则 |
| :--- | :--- | :--- | :--- |
| **大输出外置** | `>=40` 行或 `>=1,500` 字符 | 代码切片 ~200/300 行；命令输出 `>=150` 行或 `>=6,000` 字符（`git diff` 豁免） | 严禁同文件混写 40 行与 150 行 |
| **隔离触发** | 事前计数：`>3` 文件或统一累计 `>=4` 次查询/探索/排障；调度器故障禁降级 | 未知目录不盲扫，大范围探索委派子代理（显式只读+目标/范围/已排除项）；熔断 2 次失败 / 5 次无增量；不可用时缩范围经确认继续 | 按基座择一，不混用两套计数器 |
| **路径隐私** | 私密路径整体替换 `[REDACTED:<TYPE>]`（支持配置敏感目录） | 机密值严禁泄露；普通路径与文件名一般不属于机密，可按需引用；`.env` 只写占位模板 `KEY=` | 明确区分「机密值/受保护私密路径」与「普通代码/系统排查路径」 |
| **变形秘密** | 零片段替换 `[REDACTED:<TYPE>]`，边界不明整项阻断 | 禁止半打码、拆分、编码或改写转述，引用整值替换 `[REDACTED:<TYPE>]` | 三技能统一对齐：变形秘密等于原秘密 |
| **日志落点** | L3 内容寻址存储（过渡期按本地约定） | 方案 A（统一本地目录如 `<LOG_ROOT>\<timestamp>\` 或 `~/.local/state/agy-logs/<timestamp>/`）或方案 B（`.agent_out/` + 全局 `core.excludesFile`）二选一 | 同一环境只固定一种日志落点，不改项目 `.gitignore` |

---

## 四、通用路由提示词（任意 AI 可直接执行）

复制下面提示词发给任意具备文件读写（或 GitHub 读取）能力的 AI，替换尖括号占位符即可完成「自动路由 + 去重审计 + 备份落盘 + 装后探针」：

```text
你现在负责依据三份治理技能，为当前工作区/环境审计并增量优化常驻指令文件（AGENTS.md / CLAUDE.md / GEMINI.md）。

## 输入信息
- 目标常驻文件路径：<填写路径，例如 ./AGENTS.md 或 ~/.gemini/AGENTS.md>
- 目标运行环境：<填写其一，或写“由你根据目录与工具自动探测”：路由 A 可控多代理工作区 | 路由 B 终端 Coding CLI（如 agy / Claude Code / Codex） | 路由 C 通用轻量 Agent>
- 技能来源：<填写本地克隆目录路径（推荐先 git clone 到本地），或写 GitHub 公开仓库 Marty-G1tHub/agent-context-governance>
  - 导航索引：CONTEXT-GOVERNANCE-GUIDE.md
  - 技能 1：skills/agent-context-engineering
  - 技能 2：skills/waste-and-fabrication-guard
  - 技能 3：skills/agy-cli-reliability-guard

## 不可逾越的硬线
1. 防限智硬线：所有改动只能减少无效上下文消耗与编造风险，严禁以压缩推理深度、规划或必要输出详细度换取省额度；此句须置于常驻规则显眼位置。
2. 单一事实来源（SSOT）：同一份规则文件内不得并存两套冲突的阈值（如 40 行与 150 行混写）、冲突的隐私路径口径或冲突的日志落点。
3. 诚实降级：当前宿主/环境尚未实现的机制（运行时出入口中间件、窗口占用仪表、确定性引用校验脚本、强制只读子代理沙箱）必须如实标注 [TODO: 待接入] 或写明“仅作执行纪律”，严禁虚构不存在的运行时保障。
4. 先审后改、改前必备：在我明确确认前，只做只读分析，严禁修改任何文件；确认后修改任何已有文件前必须先带时间戳备份。

## 执行步骤

### 第一步：只读盘点与渐进式路由加载
1. 只读检查 <目标常驻文件路径>（若不存在则按新建处理）、当前环境的规则目录（如 .agents/rules/、~/.gemini/config/rules/）与已挂载工具清单。
2. 先只读 CONTEXT-GOVERNANCE-GUIDE.md 判定环境路由（三选一，严禁无脑全量叠加），再**仅按所选路由渐进加载对应技能与参考模板**（不要跨路由通读其他基座全文，以免白烧上下文并引发阈值串味）：
   - 路由 A（可控多代理工作区）：读取 skills/agent-context-engineering/SKILL.md（核对工具契约与验收清单时再读其 CONTRACT.md），并读取 skills/waste-and-fabrication-guard/SKILL.md（及 references/patch-lines.md）去重合入防限智硬线、变形秘密、渐进披露补载、quote-first、CoVe 盲检与非重复编码执行纪律；不读取、不合入 agy-cli-reliability-guard。
   - 路由 B（终端 Coding CLI）：读取 skills/agy-cli-reliability-guard/SKILL.md、CONTRACT.md 及其 references/tier1-always-on.md、references/tier2-high-risk-guard.md 与对应系统速查（Windows 读 references/setup-and-probes.md，macOS/Linux 读 references/setup-and-probes-unix.md），再从 skills/waste-and-fabrication-guard/SKILL.md 仅去重补齐 quote-first、渐进披露补载与 CoVe 盲检措辞；不读取、不引入 agent-context-engineering 的 40 行外置与 3 次隔离口径。若宿主不支持按需规则文件，将高风险核心条款精简并入常驻层并说明原因。
   - 路由 C（通用轻量 Agent）：仅读取 skills/waste-and-fabrication-guard/SKILL.md、CONTRACT.md 与 references/patch-lines.md，采用最小版（防限智硬线、隐私底线与失效降级、quote-first、引用校验 FAIL 阻断、7 条编码执行纪律）。

### 第二步：输出审计与合入提案（停下等我确认）
修改任何文件前，输出一份简洁提案，包含：
1. 环境判定与路由结论（路由 B 需让我二选一确认日志落点：方案 A 统一本地目录 vs 方案 B .agent_out/ + 全局 core.excludesFile）；
2. 保留的原有高承重规则与清理的冗余/空模板清单；
3. 逐条合入对照表（来源技能 | 插入位置 | 机制状态：已接入 / 仅纪律 / TODO）；
4. 冲突消解说明（旧条款与新条款的收敛结果）；
5. 修改前后的字节数/非空白字符数预估对比。

### 第三步：备份与落盘（仅在我确认后执行）
1. 修改已有文件前先创建带时间戳的备份（如 AGENTS.md.YYYYMMDD-HHMMSS.bak）。
2. 增量写入优化后的常驻文件；如走路由 B 需落盘按需高风险护栏文件，以 UTF-8（无 BOM）写入宿主对应的 rules 一级目录（已有同名文件同样先备份）。
3. 落盘后汇报备份路径、修改前后字节数与完整 SHA-256（64 位十六进制），并做四项 SSOT 自检（防限智硬线在位、隐私无矛盾、阈值无冲突、未接入机制无夸大）。

### 第四步：输出新会话验收探针
按最终路由参照对应技能的 PROMPTS.md 给出 2–5 道可直接复制到全新会话测试的短题探针（限制输出 <=6 行）及 PASS 标准，覆盖：隐私底线与变形秘密、对应路由的切片/外置与熔断边界、查证与防编造（quote-first / [未核实] / V2 / 禁删断言），以及（路由 B）按需层触发、终端 UTF-8 日志落盘与子代理只读委派。
```
