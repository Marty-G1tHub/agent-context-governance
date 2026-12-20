# agy-cli-reliability-guard

面向 **Antigravity CLI（`agy`）及同类终端 Coding CLI** 的两层轻量化额度、隔离与可靠性规则包。零外部中间件依赖，直接依托原生 `rg`/`read_file`/终端与按需规则机制落地，只减少无效消耗与编造风险，不限制推理深度、规划与必要详细度。

## 文件导航

```text
agy-cli-reliability-guard/
├── SKILL.md                           # Agent 技能正文：两层架构、落盘工作流与避坑红线
├── README.md                          # 本页：人类入口说明、与相邻技能关系与代价边界
├── CONTRACT.md                        # 部署与合入时的输入、输出、判定约定与不承诺项
├── PROMPTS.md                         # 给人复制的部署提示词与 5 题新会话探针（不随技能加载）
└── references/
    ├── tier1-always-on.md             # 第一层：常驻核心模板（含统一日志 / 工作区日志两套口径）
    ├── tier2-high-risk-guard.md       # 第二层：按需高风险规则模板（含 trigger: model_decision）
    ├── setup-and-probes.md            # Windows：PowerShell 7 切换、全局忽略脚本与 3 步实测兜底速查
    └── setup-and-probes-unix.md       # macOS / Linux：bash/zsh UTF-8 locale、全局忽略脚本与对等模板
```

## 快速上手

1. 先按运行系统准备终端与日志落点：
   - **Windows**：按 [references/setup-and-probes.md](./references/setup-and-probes.md) 确认终端已切到 **PowerShell 7（`pwsh`，默认 UTF-8）**，并选定日志落点（统一本地目录如 `<LOG_ROOT>\` / `%LOCALAPPDATA%\agy-logs\`，或工作区 `.agent_out/` + Git 全局 `core.excludesFile`）。
   - **macOS / Linux**：按 [references/setup-and-probes-unix.md](./references/setup-and-probes-unix.md) 核对 UTF-8 locale 与 `rg`，并选定日志落点（`~/.local/state/agy-logs/` 或 `.agent_out/` + Git 全局 `core.excludesFile`）。
2. 备份现有 `AGENTS.md`，将 [references/tier1-always-on.md](./references/tier1-always-on.md)（macOS / Linux 用 [references/setup-and-probes-unix.md](./references/setup-and-probes-unix.md) 第 4 节对等模板）增量合入并清理冲突旧条款（保持隐私与日志路径单一事实来源）。
3. 将 [references/tier2-high-risk-guard.md](./references/tier2-high-risk-guard.md) 以 UTF-8（无 BOM）写入全局 `~/.gemini/config/rules/high-risk-guard.md`（或项目一级目录 `.agents/rules/high-risk-guard.md`）。
4. 开全新 `agy` 会话，按 [PROMPTS.md](./PROMPTS.md)（macOS / Linux 探针 3 见 [references/setup-and-probes-unix.md](./references/setup-and-probes-unix.md)）跑完 5 道生效探针，并用 `/agents` 面板打开子代理详情视图核对实际调用工具与权限边界。

## 与相邻技能的关系

三份上下文治理技能的分层路由与防冲突规则见总导航 [CONTEXT-GOVERNANCE-GUIDE.md](../../CONTEXT-GOVERNANCE-GUIDE.md)：

- [agent-context-engineering](../agent-context-engineering/SKILL.md)：面向可控多代理工作区（自建或可接入本地中间件的编排环境）的完整上下文工程与 Phase 1–3 本地工具体系。本技能是其面向封闭/半封闭终端 Coding CLI（如 `agy`）的轻量化实战落地版，去掉了需自建中间件与窗口仪表的重条款。
- [waste-and-fabrication-guard](../waste-and-fabrication-guard/SKILL.md)：通用常驻规则的 12 处轻量增量补丁与 7 条编码执行纪律包。本技能沿用了其「不限制推理深度」硬线、变形秘密口径与防编造思路，并补齐了 Coding CLI 专属的 150 行外置阈值、`git diff` 豁免、最小测试起跑、禁放宽断言、`.env` 写模板、子代理空白上下文委派与 `model_decision` 两层拆分。

## 体量与代价

- 第一层常驻核心约 1,200 非空白字符（粗估约 1–1.3K token/轮，远低于 20K 规则总预算与 24 KB 单规则文件截断上限）；第二层按需高风险护栏约 500 非空白字符，平时仅注入路径与 `description`。
- 阈值（单次 200 行 / 整读 300 行、外置 150 行 / 6,000 字符、连续失败 2 次 / 无增量 5 次）均为本地实战约定，无外部统一基准，可按实际工作流微调。
