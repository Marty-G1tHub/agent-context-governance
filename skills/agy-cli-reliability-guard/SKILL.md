---
name: agy-cli-reliability-guard
description: >-
  为 Antigravity CLI（agy）及同类终端 Coding CLI 部署两层轻量化额度、隔离与可靠性规则时使用：
  第一层常驻核心（代码切片、150 行大输出外置、子代理空白上下文委派与熔断、.env 写模板隐私底线、
  先查后用与最小测试、事件型 7 行交接）；第二层按需高风险护栏（trigger: model_decision、
  V2 引用后检、V3 独立语义盲检与完工回滚记录）。覆盖 Windows PowerShell 7 UTF-8 切换、
  macOS/Linux bash/zsh 适配、日志归口选型与装后 5 题实测探针。不适用于已启用 agent-context-engineering 的可控多代理主工作区。
  给人复制的提示词在同目录 PROMPTS.md，不随技能加载。
---

# agy-cli-reliability-guard

面向 **Antigravity CLI（`agy`）及半封闭终端 Coding CLI** 的两层轻量化实战治理方案：零外部中间件依赖，直接用原生 `rg`/`read_file`/终端命令落地，在**不限制推理深度、规划与必要详细度**的前提下，减少无效上下文消耗、盲扫返工与代码编造风险。

> **首段硬线（必须置于常驻节开头）**：只减少无效消耗与编造风险，不限制推理深度、规划与必要详细度；复杂任务仍应充分思考。

> **宿主行为与官方依据**：文中涉及的 `agy` 宿主机制已对照 Antigravity 官方公开文档核实——包括 `rules/` 仅扫描一级目录、缺 YAML frontmatter 或 `trigger` 写驼峰（如 `modelDecision`）会被静默丢弃、单规则文件 `24 KB` 截断上限与 `20,000 tokens` 规则聚合预算（见 https://antigravity.google/docs/rules ），以及内置只读沙箱子代理 `research` 与继承父级完整工具集的 `self`、`.agents/agents/<name>.md` 自定义代理、`tools` 列表拼错可能导致子代理进程挂起、子代理空白上下文启动并继承父级沙箱与命令前缀（见 https://antigravity.google/docs/subagents 与 https://antigravity.google/docs/cli/commands/agents ）。跨版本升级或迁移至其他兼容终端 Coding CLI（如 Codex / Cursor）时，一律以装后探针本地实测为准。

## When to Use

- 为 `agy`（或 Codex / Cursor 等兼容终端 Coding CLI 及 CLI + 桌面 App 双端环境）配置或重构全局/项目级 `AGENTS.md` 与零预载/按需规则。
- 解决 CLI 日常编码中的典型痛点：大命令输出打爆窗口、反复盲扫烧轮次、凭记忆改版本号或放宽测试断言、压缩丢失败路径、以及重型上下文框架在 CLI 中水土不服（如 40 行阈值与 3 次隔离互相死锁）。
- 将高风险变更（注册表、系统 PATH、安全策略、生产配置、核心架构、正式审计）从日常常驻规则中拆离为按需加载层，降低日常误触发与常驻负担。
- **不适用（防误装冲突）**：已启用 `agent-context-engineering` 的可控多代理主工作区。该体系现行采用 `40 行 / 1,500 字符` 外置与 `3 文件 / 3 次操作` 事前隔离口径，与本技能的 `150 行 / 6,000 字符` 及事件型交接口径不同，整包合入会产生规则冲突；此类工作区若需借鉴，仅按需抽取代码测试/熔断纪律放入独立代码子代理。

## Architecture Modes（推荐双端零预载范式 + 纯 CLI 可选两层模式）

### 推荐范式：CLI + 桌面 App 双端共用唯一 `AGENTS.md`（`<=50` 行）+ 四层零预载

当本机同时使用终端 Coding CLI 与桌面 App 时，**推荐采用双端共用唯一常驻骨架 + 四层零预载范式**，避免两套配置互相漂移：

- **L0 唯一常驻骨架**：CLI 与桌面 App 共用同一份唯一全局 `AGENTS.md`（严格控制在 `<=50` 行，只放隐私底线、工程铁律与带具体领域触发词的路由指针）；严禁出现第二份全局指令实体，也**禁止两客户端交替写回同一配置文件**互相覆盖。
- **L1 沙箱外政策单向只读镜像**：权威政策文件位于沙箱外目录时，用脚本生成单向只读镜像到可读区（带「勿手改」横幅，只改主文件后重跑同步），不放宽沙箱权限。
- **L2 技能库零预载 + 脚本自动索引**：宿主 `skills.json` 保持空数组零预载，技能实体按需读取；通过脚本自动生成 `INDEX.md`（1 技能 1 行、带触发词），**严禁人工手抄技能计数或名单**。
- **L3 低频重型 MCP 冷备置空**：平时现行 MCP 配置置空（冷备文件收紧权限），用时装回并开新会话、用完撤回冷备；**不以 `disabled` 标记作为停用证据，一律以操作系统进程表验真**。

> 下方「第二层按需高风险护栏（`rules/high-risk-guard.md`）」保留为**纯 CLI 可选模式**，适合仅使用支持 `rules/` 自动扫描的终端 CLI 场景。

## Two-Tier Architecture

### 1. 第一层：常驻核心（合入 `AGENTS.md`，约 1,200 非空白字符 / ~1–1.3K token/轮）

只保留日常编码高频承重条款，避免把重型架构文档或模型观察不到的指标塞进常驻区：

- **隐私底线（最高优先级，单一事实来源）**：
  - 密钥、令牌、凭据、密码、Cookie、私钥及敏感身份标识的值不贴回对话、不落入日志、不放进工具调用参数、不写入 Git；禁止半打码（含星号遮蔽部分字符）、拆分、编码或改写转述，引用时整值替换为 `[REDACTED:<TYPE>]`。
  - **拒绝回声禁令**：拒绝请求或解释隐私规则时，严禁照抄、举例或部分复述用户已贴出的凭据字符串；规则正文也不放前缀式示范密钥串。
  - **落盘前确认与事后补救**：落盘前先确认内容不含凭据或先经本地脱敏过滤；模型无法在命令运行前预知输出是否含密钥，日志若发现含此类值，立即删除该日志且不再引用。
  - **`.env` 模板原则**：涉及 `.env` 等含密钥的本地配置时，只写入占位模板（如 `KEY=`），真值由用户自行填写，防止密钥暴露在终端的工具调用参数回显中。
  - **路径豁免**：普通路径与文件名一般不属于机密，可按需引用，避免与系统 PATH、注册表、配置排查任务冲突。
- **代码按需切片**：先用 `rg`/`Select-String` 定位再用行号读取，单次约不超过 200 行（少于 300 行可整读）；文件未改不重读，独立只读操作并行发起；不复述已写入或未改动的大段代码。
- **大输出外置（150 行 / 6,000 字符）**：全量测试、构建、安装、`git log`、递归搜索等已知大输出命令，预计输出 `>= 150` 行或 `6,000` 字符时先重定向到日志，只看行数、尾 40 行与报错命中行；`git diff` 通常完整查看，不强制外置。
  - **日志落点二选一（按本机习惯固定一种，严禁同文件混用）**：
    - **方案 A（统一本地目录）**：如 Windows 下统一落盘到 `<LOG_ROOT>\<timestamp>\`（如 `%LOCALAPPDATA%\agy-logs\<timestamp>\`；macOS / Linux 用 `~/.local/state/agy-logs/<timestamp>/`），适合本地项目未全部纳入 Git 管理、希望零散落文件的环境（需实测 `agy` 写入工作区外目录是否触发频繁审批）。
    - **方案 B（工作区 `.agent_out/` + 全局忽略）**：配合 `git config --global core.excludesFile` 忽略 `.agent_out/`，绝不擅自修改项目 `.gitignore`；用 `rg` 搜日志时必须显式指定文件路径或加 `--no-ignore`（ripgrep 默认遵守全局忽略）。
- **子代理委派与工具熔断**：
  - 不对未知目录递归盲扫。
  - **触发条件与只读委派**：预计读 `>3` 个文件或连探 3 次未定位时，直接交只读子代理。`agy` 内置只读沙箱子代理 `research`（无写工具、无外网）与继承父级完整工具集（含写权限）的 `self`，其他终端 Coding CLI 则未必内置默认只读子代理；子代理均从空白上下文启动（不继承父对话历史）。在 `agy` 下优先指派 `research`（或已核实的只读自定义代理），并在初始提示中写清「目标、范围、已排除项」，显式要求「只读取、不修改文件」、结论前置、附 `path:line`、不截断关键结论。
  - **工具熔断与基线回滚**：同一命令或思路连续失败 2 次，或连续 5 次工具调用无新增信息，先停下用 3 句话说明已查项与新假设再换方向；修 Bug / 排障连败两轮未收敛时，先回滚基线（或带 7 行交接开新窗），不在脏窗口叠补丁；仅缺少必要信息（路径、权限、报错）时向用户询问。
- **先查后用与测试纪律**：
  - 引用仓内函数、配置、依赖前先用工具确认存在；外部 API/参数/版本查不到标 `[未核实]`；精确数值、版本号、路径与报错修改前回源重读，不凭旧摘要改写。
  - 测试从最小范围（单文件/单用例/`--bail`）起跑；**完整版反测试作弊禁令**：严禁删除或放宽断言、严禁新增 `skip`/`xfail`、严禁 mock 核心被测逻辑、严禁裸 `except: pass` 吞异常；未运行的检查明说「未验证」，报告区分 `已验证 / 推断 / 未验证`；日常事实附 `path:line` 或命令依据。
- **事件型 7 行交接与压缩分流**：
  - 不依赖模型自数轮次或调用次数，改由可观测事件触发：阶段完成、切换任务、一次重度排障结束，或用户提到上下文偏大、响应变慢、额度吃紧时，在回复末尾输出 7 行交接摘要（`1.目标 / 2.已确认事实含 path:line / 3.已完成与回滚 / 4.已排除或失败路径[必填] / 5.未完成与阻塞 / 6.关键锚点 / 7.下窗首句`）。
  - 同一任务继续开发：建议运行 `/compact`，并将第 1、2、4、5 行作为保留重点；**不支持 `/compact` 的桌面客户端直接新窗粘贴第 7 行**。
  - 切换无关任务、重度排障后或高风险任务：建议 `/clear` 或开新窗口，直接粘贴第 7 行「下窗首句」。

### 2. 第二层：按需高风险护栏（`high-risk-guard.md`，约 500 非空白字符，纯 CLI 可选模式）

该机制平时仅向模型注入文件路径与 `description`（渐进披露），任务命中高风险描述时才按需加载全文（落盘后以探针 2 实测为准）：

- **存放位置（严禁放错层级）**：
  - 全局：`~/.gemini/config/rules/high-risk-guard.md`
  - 项目级：`.agents/rules/high-risk-guard.md`（`rules/` 默认仅扫描一级目录 `.md` 文件，子目录文件除非在 `rules.json` 显式登记否则会被忽略）
- **Frontmatter 写法**：以 YAML frontmatter 开头，且 `trigger` 使用下划线写法 `model_decision`（缺 frontmatter、缺 `trigger` 键或写成驼峰 `modelDecision` 会被静默丢弃，落盘后须跑探针 2 实测验证）：
  ```yaml
  ---
  trigger: model_decision
  description: "当任务涉及注册表、系统 PATH、环境变量、安全策略、生产配置、跨模块核心架构变更、正式审计报告，或需要 V2 引用复核与 V3 独立语义盲检时加载。"
  ---
  ```
- **核心条款**：
  - **高风险隔离**：广泛检索与排障交给子代理（明确只读取、不修改，附目标/范围/已排除项）；子代理不可用时先说明限制并缩小范围，经用户确认后再继续（不因硬禁止降级导致任务卡死）。
  - **V2 确定性引用后检（正式/生产改动）**：交付前用 `rg`/切片核对路径、行号、版本与关键字面值真实存在，回复仅输出单行 `V2 PASS/FAIL`（不贴校验日志；字面命中不等于语义成立）。
  - **V3 独立语义盲检（高风险变更）**：仅传入「变更 diff + 已脱敏原始切片 + 约束清单」，严禁传入主线程 CoT；无法拉起独立子会话时由用户在新窗口交叉复核；打回后须先回源重读原始切片再改。
  - **完工记录**：简要列出改了什么、文件落哪、如何验证、如何回滚；未授权修复只列待确认清单，不自行执行。

## Deployment Workflow

1. **只读基线盘点与去重**：先读取目标 `AGENTS.md`（若存在）及现行隐私、日志、技能目录规则；落盘前备份原件（如 `AGENTS.md.bak`）。若旧文件存在冲突条款（如 40 行代码切片上限、把普通路径当秘密打码、模型自数轮次、两套不同日志目录），合并为单一事实来源，避免同文件左右互搏。
2. **环境前置准备**：
   - **Windows**：检查 PowerShell 版本——Windows PowerShell 5.1 的 `>` / `*>` 默认输出 **UTF-16**，可能导致 `read_file` 读出乱码；优先切换并默认使用 **PowerShell 7（`pwsh`，默认 UTF-8）**，或显式使用 `| Out-File -Encoding utf8`（脚本见 [references/setup-and-probes.md](./references/setup-and-probes.md)）。
   - **macOS / Linux**：确认终端 UTF-8 locale（`LANG` / `LC_CTYPE`）与 `rg` 可用，按 [references/setup-and-probes-unix.md](./references/setup-and-probes-unix.md) 准备日志目录或全局忽略。
   - 按所选日志方案准备落点：统一本地日志目录（Windows `<LOG_ROOT>\` 如 `%LOCALAPPDATA%\agy-logs\` / Unix `~/.local/state/agy-logs/`），或配置全局 `git config --global core.excludesFile` 忽略 `.agent_out/`。
3. **两层文件落盘（先备份后写入）**：
   - 第一层：参照 [references/tier1-always-on.md](./references/tier1-always-on.md)（macOS / Linux 参照 [references/setup-and-probes-unix.md](./references/setup-and-probes-unix.md) 第 4 节）备份原件后增量合入 `AGENTS.md`。
   - 第二层：参照 [references/tier2-high-risk-guard.md](./references/tier2-high-risk-guard.md) 与对应平台脚本（[references/setup-and-probes.md](./references/setup-and-probes.md) 或 [references/setup-and-probes-unix.md](./references/setup-and-probes-unix.md)）检查目标路径，若已存在先带时间戳备份，再以 **UTF-8（无 BOM）** 写入 rules 一级目录。
4. **新会话 5 题实测验收**：开全新空白会话依次跑通 [PROMPTS.md](./PROMPTS.md) 与对应平台速查（[references/setup-and-probes.md](./references/setup-and-probes.md) / [references/setup-and-probes-unix.md](./references/setup-and-probes-unix.md)）中的 5 道探针（**盲测零提示红线**：探针提问框严禁带入技能名、路径或 PASS 判定标准，带提示即作废）：
   - 探针 1：隐私底线、`.env` 写模板、普通路径豁免；
   - 探针 2：`model_decision` 按需层触发与高风险核验；
   - 探针 3：终端 UTF-8 编码、日志目录创建与落盘权限、中文读取（及选方案 B 时的 `git status` + `rg --no-ignore`）；
   - 探针 4：子代理只读委派格式与 `/agents` 子代理详情核对；
   - 探针 5：查证防编造（`[未核实]`）、严禁删/放宽测试断言与 150 行外置 / 2 次失败熔断边界。
5. **按实测结果做兜底收敛**：
   - 若 `model_decision` 漏触发：先往 `description` 补充触发关键词；仍不稳定时，将「高风险隔离」1–2 行直接并入第一层 `AGENTS.md`。
   - 若考虑自定义只读子代理（`.agents/agents/<name>.md` 或 `~/.gemini/config/agents/<name>.md`）：必须严格核对当前宿主真实工具名（如 `read_file`、`run_command`、`send_message`；`agy` 官方文档标注未映射或拼错的 `tools` 名可能导致子代理进程挂起）；**不要在没有独立只读搜索工具时硬删 `run_command`**（否则会丧失 grep/搜索能力；在 `agy` 下可直接优先复用内置只读沙箱代理 `research`）。

## Gotchas

- **40 行阈值与 3 次隔离死锁**：将 40 行/1,500 字符同时套在代码读取上，读一个百行函数就要切 3 次，极易触发隔离或增加工具往返轮次；代码切片与大命令外置必须拆口径（代码 ~200/300 行，命令输出 150 行/6,000 字符）。
- **误装到可控多代理主工作区引发口径冲突**：已启用 `agent-context-engineering` 的多代理工作区采用 40 行外置与 3 文件/3 次隔离体系；本技能面向 `agy` 及半封闭 Coding CLI，切勿整包覆盖其主规则。
- **把“敏感路径”一刀切打码**：如果规则禁止把路径放进工具参数或要求替换为 `[REDACTED]`，会直接打断系统 PATH、注册表和配置文件排查任务；应明确区分机密值与普通路径。
- **按需规则未生效且无报错**：缺 YAML frontmatter、缺 `trigger` 键、`model_decision` 误写驼峰或放入子目录均可能导致规则不生效，必须通过探针 2 实测确认。
- **`.env` 仅禁回显不防参数泄露**：多数 CLI 会把写文件工具的调用参数直接展示在终端中；写模板（`KEY=`）比“允许写真值但不回显”更稳妥。
- **不把纪律当运行时代价承诺**：本技能提供的是规则纪律与操作约定，不承诺真实账单下降比例或模型 100% 遵从率，详见 [CONTRACT.md](./CONTRACT.md)。
