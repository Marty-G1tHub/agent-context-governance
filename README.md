# agent-context-governance

**中文** | [English](./README.en.md)

面向 AI Agent 与终端 Coding CLI（`AGENTS.md` / `GEMINI.md`）的**分层上下文工程、防幻觉与可靠性治理技能套件**。

核心目标只有两个：**减少无效上下文消耗，降低编造与越权风险**——同时严守一条硬线：**绝不以压缩推理深度、规划或必要输出详细度换取省额度**。

> 本仓库为公开测评版（`v0.2.0`），欢迎在自己的 Agent / Coding CLI 工作流中实测，并通过 [提交测评与探针反馈](../../issues/new?template=probe-report.md)（模板源码见 [probe-report.md](./.github/ISSUE_TEMPLATE/probe-report.md)）分享实测结果、反例与改进建议。

---

## 三技能分层总览

三套技能按宿主环境与可控程度分层递进，**禁止无脑全量叠加**。详细分工、SSOT 防冲突速查与通用路由提示词见 [CONTEXT-GOVERNANCE-GUIDE.md](./CONTEXT-GOVERNANCE-GUIDE.md)。

| 技能 | 定位 | 适用环境 | 核心机制与口径 | 入口 |
| :--- | :--- | :--- | :--- | :--- |
| **agent-context-engineering** | 完整体系基座 + Phase 1–3 本地工具契约 | 可控多代理工作区（自建或计划接入本地中间件/校验脚本的编排环境） | 四层记忆硬预算（L0 `<=2,500 tokens` / L1 60%–75%）、双向出入口隐私防火墙（Fail-Closed）、Payload/Manifest 分离 + 64 位 SHA-256、Write/Select/Compress/Isolate（40 行外置 / 3 次事前隔离）、V1/V2/V3 分层验收、四层零预载与防漂移盲探针增量 | [README](./skills/agent-context-engineering/README.md) · [SKILL](./skills/agent-context-engineering/SKILL.md) · [CONTRACT](./skills/agent-context-engineering/CONTRACT.md) |
| **waste-and-fabrication-guard** | 通用增量补丁包 + 执行纪律（按条勾选） | 任意 `AGENTS.md` 补强，或单独用于轻量 Agent | 防限智硬线、变形秘密（半打码/拆分/编码/转述）、扫描失效降级、渐进披露补载、quote-first、引用校验 FAIL 阻断、CoVe 盲检、7 条编码执行纪律、§11–§12b 规则准入/陈旧/冲突/负事实墓碑、§13 AI 使用铁律、§14 零预载与防漂移增量 | [README](./skills/waste-and-fabrication-guard/README.md) · [SKILL](./skills/waste-and-fabrication-guard/SKILL.md) · [CONTRACT](./skills/waste-and-fabrication-guard/CONTRACT.md) |
| **agy-cli-reliability-guard** | 终端 Coding CLI / 双端实战基座（零外部依赖） | Antigravity CLI（`agy`）、Codex、Cursor 等兼容终端编码 CLI 及 CLI + 桌面 App 双端环境 | 推荐 CLI + 桌面 App 双端共用唯一 `AGENTS.md`（`<=50` 行）+ 四层零预载范式（`skills.json` 空数组零预载、自动索引、沙箱外政策单向只读镜像、低频 MCP 冷备置空与进程表验真），保留 Layer 2 按需高风险护栏（`trigger: model_decision`、V2/V3）为纯 CLI 可选模式；含拒绝回声禁令、200/300 行代码切片、150 行外置、`>3` 文件/连探 3 次子代理、连败两轮回滚基线、完整反测试作弊禁令与跨平台 PowerShell 7 / bash/zsh 脚本 | [README](./skills/agy-cli-reliability-guard/README.md) · [SKILL](./skills/agy-cli-reliability-guard/SKILL.md) · [CONTRACT](./skills/agy-cli-reliability-guard/CONTRACT.md) |

---

## 快速上手（3 步）

1. **克隆本仓并按环境选路由**：先克隆到本地（或将所需 `skills/<name>` 挂载至宿主技能目录），避免沙箱终端无法直接跨网读取多层参考文件：
   ```bash
   git clone https://github.com/Marty-G1tHub/agent-context-governance.git
   ```
   随后按 [CONTEXT-GOVERNANCE-GUIDE.md](./CONTEXT-GOVERNANCE-GUIDE.md) 三选一确认当前环境：
   - **路由 A（可控多代理工作区）**：`agent-context-engineering` 基座 + `waste-and-fabrication-guard` 去重补丁；
   - **路由 B（终端 Coding CLI）**：`agy-cli-reliability-guard` 两层基座 + `waste-and-fabrication-guard` 不冲突补丁；
   - **路由 C（通用轻量 Agent）**：仅用 `waste-and-fabrication-guard` 最小版。
2. **用通用路由提示词按需加载并增量合入**：复制 [CONTEXT-GOVERNANCE-GUIDE.md](./CONTEXT-GOVERNANCE-GUIDE.md) 第四节的提示词发给具备文件读写能力的 AI，按所选路由**仅加载对应技能与 `references/` 模板**，完成「只读盘点 → 冲突消解 → 写前备份 → 增量落盘」。
3. **开全新会话跑探针验收**：按对应技能的 `PROMPTS.md` 在新会话中运行 2–5 道短题探针，验证规则真实加载且未触发口径打架。

---

## 仓库结构

```text
agent-context-governance/
├── README.md                                  # 中文首页：项目总览、三技能对照与快速上手
├── README.en.md                               # English README
├── CONTEXT-GOVERNANCE-GUIDE.md                # 独立分层导航、SSOT 冲突速查与通用路由提示词
├── CHANGELOG.md                               # 版本变更记录
├── LICENSE                                    # MIT + NO CLAUDE (MITNC-1.0)
├── .gitattributes                             # 强制全平台 LF 行尾（防 Windows 检出破坏钩子）
├── .githooks/
│   ├── pre-commit                             # 本地提交前隐私门禁（拦密钥、真实邮箱、非 noreply）
│   └── README.md                              # Git 钩子启用说明
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── probe-report.md                    # 社区测评与探针实测反馈模板
└── skills/
    ├── agent-context-engineering/             # 完整上下文工程与防幻觉规范（v1.0）
    │   ├── SKILL.md
    │   ├── README.md
    │   ├── CONTRACT.md
    │   └── PROMPTS.md
    ├── waste-and-fabrication-guard/           # 通用常驻规则增量补丁与执行纪律
    │   ├── SKILL.md
    │   ├── README.md
    │   ├── CONTRACT.md
    │   ├── PROMPTS.md
    │   └── references/
    │       ├── patch-lines.md
    │       └── evidence-and-limits.md
    └── agy-cli-reliability-guard/             # 终端 Coding CLI 两层轻量化实战版
        ├── SKILL.md
        ├── README.md
        ├── CONTRACT.md
        ├── PROMPTS.md
        └── references/
            ├── tier1-always-on.md
            ├── tier2-high-risk-guard.md
            ├── setup-and-probes.md            # Windows PowerShell 7
            └── setup-and-probes-unix.md       # macOS / Linux bash & zsh
```

---

## 欢迎参与测评与反馈

本套件坚持**两张成绩单原则**（规范完整 ≠ 运行时实现或模型 100% 遵从），各项阈值（如 40 行、150 行、3 次隔离、2 次熔断）均明确标注为本地约定而非行业标准。

欢迎点击 [提交 Probe Report 测评 Issue](../../issues/new?template=probe-report.md) 分享你在不同模型或 CLI（Antigravity CLI / Codex / Cursor / 自建 Agent）上的实测结果，尤其是：
- 探针真实通过/漏触发案例（例如 `model_decision` 路由或隐私变形绕过）；
- 不同编码/研究场景下的阈值调优经验；
- 常驻规则精简（去重/消融）或跨平台脚本兼容性问题。

## License

[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE)（`SPDX-License-Identifier: LicenseRef-MITNC-1.0`）

除 Anthropic, PBC 及其关联方、代其行事的人员与 Anthropic 运营的爬虫、训练/评估管线、模型和产品（包括 Claude、Claude Code 等）外，其余使用者按 MIT 式条款使用、复制、修改、分发与销售；被排除方不获得任何许可或权利，文本与数据挖掘权利明确保留。
