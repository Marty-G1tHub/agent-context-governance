# CONTRACT

本技能用于将两层轻量化规则部署到 `agy` 或同类终端 Coding CLI 时的输入、输出、判定约定与边界说明。本目录不包含运行时中间件代码；规则条款属于执行纪律与宿主原生能力编排。

## 输入

- 现行目标 `AGENTS.md`（如有）及既有本机约束（如隐私条款、日志目录、技能目录禁令）。
- 日志落点选择（二选一）：
  - **方案 A**：统一本地日志目录（如 Windows `<LOG_ROOT>\<timestamp>\` 或 `%LOCALAPPDATA%\agy-logs\<timestamp>\`；Unix `~/.local/state/agy-logs/<timestamp>/`）。
  - **方案 B**：工作区 `.agent_out/` + `git config --global core.excludesFile`。
- 宿主环境实测状态：Shell 与 UTF-8 环境（Windows PowerShell 5.1 vs 7+ / Unix locale）、`rules/` 目录位置、内置只读子代理（如 `agy` 的 `research`）及 `/agents` 面板状态。

## 输出

- 备份后的旧版 `AGENTS.md` 路径与更新后的 `AGENTS.md`（单一事实来源，无隐私或日志路径口径冲突）。
- 以 UTF-8（无 BOM）落盘的按需规则文件 `high-risk-guard.md`（位于 `~/.gemini/config/rules/` 或 `.agents/rules/` 一级目录）；若目标文件已存在，附带写入前的时间戳备份路径。
- 5 题新会话实测探针的 `PASS / FAIL` 验收记录与兜底处置结论（含 `/agents` 子代理详情核对结果）。

## 判定标准

- **防限智硬线**：任何合入条文不得以压缩推理深度、规划或必要输出详细度换取省额度；出现此类条文直接打回。
- **适用范围与防误装**：仅用于 `agy` 及半封闭终端 Coding CLI；不得整包覆盖已启用 `agent-context-engineering`（40 行外置 / 3 次隔离口径）的可控多代理主工作区。
- **写前必备份**：修改已有 `AGENTS.md` 或覆盖已有 `high-risk-guard.md` 前必须保留旧版备份，禁止静默无备份覆盖。
- **单一事实来源（SSOT）**：同一份 `AGENTS.md` 中不得并存两套互相冲突的隐私规则（例如同时写“私密路径整段打码”与“普通路径可按需引用”）或两套冲突的日志存放位置。
- **按需层格式与实测**：`high-risk-guard.md` 以 YAML frontmatter 开头，含下划线写法的 `trigger: model_decision` 与覆盖高风险关键词的 `description`，位于 `rules/` 一级目录，并以新会话探针 2 实测命中为准。
- **隐私与 `.env` 边界**：
  - 密钥、令牌、凭据等机密值不贴回对话、不落日志、不进工具调用参数、不进 Git；禁止半打码、拆分、编码或改写转述；日志发现含密钥必须事后删除并停止引用。
  - `.env` 等含密钥本地配置仅写入占位模板（`KEY=`），不通过写文件工具直接落真值。
- **子代理诚实约束**：不得无条件假设所有 CLI 或所有子代理（如 `agy` 的 `self`）默认只读；在 `agy` 下大范围探索应优先指派内置只读 `research` 子代理，且委派提示必须自带目标、范围、已排除项与显式只读要求；子代理不可用时允许说明限制、缩小范围并经用户确认后继续，不得造成无解卡死。
- **编码与搜索实测**：确认日志父目录创建后重定向写出并用 `read_file` 读回中文无乱码（Windows 用 PowerShell 7 UTF-8 或 `Out-File -Encoding utf8`，Unix 确认 UTF-8 locale）；采用方案 B 时确认 `git status` 干净且 `rg --no-ignore` 可命中日志。

## 跨版本边界与不承诺

- **宿主行为跨版本与跨 CLI 差异**：文中 `agy` 规则与子代理机制基于 Antigravity 官方公开文档（`antigravity.google/docs/rules`、`subagents`），但不同 CLI 版本及其他终端 Coding CLI（Claude Code / Codex）的具体加载机制可能存在差异，一律以部署时的本地探针实测为准。
- **不承诺真实账单下降幅度**：缓存命中策略、分词器与具体任务形态不同，省额度效果需以实际使用观测为准。
- **不承诺运行时硬安全隔离**：在无外部出入口中间件的封闭/半封闭 CLI 中，隐私与只读规则依赖提示词纪律与宿主沙箱，不能替代前置扫描器或密钥管理服务。
- **不承诺 `model_decision` 100% 触发**：按需加载依赖模型对 `description` 的匹配判断；若实测漏触发，须通过补充关键词或将核心隔离句并入第一层兜底。
- **不将本地阈值宣称为行业标准**：200/300 行、150 行/6,000 字符、2 次失败/5 次无增量均为本地约定，无外部实证基准。
