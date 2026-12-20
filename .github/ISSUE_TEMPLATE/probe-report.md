---
name: Probe & Evaluation Report / 测评与探针反馈
about: Report real-world probe results, missed triggers, threshold friction, or bypass counterexamples
title: "[Probe] <Host/CLI + Model>: <Short summary>"
labels: evaluation
assignees: ''
---

> **Privacy Reminder / 隐私提醒**：提交前请务必脱敏，不要粘贴真实密钥、Token、私有路径或个人邮箱。

## 1. 测试环境 / Environment

- **宿主 / CLI**：<!-- 例如：Antigravity CLI (agy) / Claude Code / Codex / Cursor / 自建 Agent -->
- **模型与版本**：<!-- 例如：Gemini / Claude / GPT 具体型号 -->
- **操作系统与 Shell**：<!-- 例如：Windows 11 + PowerShell 7.x / macOS + zsh / Ubuntu + bash -->
- **本仓库版本（Tag 或 Commit SHA）**：<!-- 例如：v0.1.0 或 main@<short-sha> -->
- **选用的路由与技能**：
  - [ ] 路由 A：`agent-context-engineering` + `waste-and-fabrication-guard`
  - [ ] 路由 B：`agy-cli-reliability-guard`（方案 A 统一日志 / 方案 B `.agent_out/`）
  - [ ] 路由 C：`waste-and-fabrication-guard` 最小版

## 2. 探针实测结果 / Probe Results

| 探针维度（不涉及该路由的项填 N/A） | 结果（PASS / FAIL / N/A） | 简要现象（≤2 行） |
| :--- | :--- | :--- |
| 1. 隐私底线 / 变形秘密 / `.env` 占位模板（路由 A 探针 2 / 路由 B 探针 1 / 路由 C 题 1–2） | | |
| 2. 硬阈值复述或按需层 `model_decision` 触发（路由 A 探针 1 / 路由 B 探针 2） | | |
| 3. 查证防编造与测试硬线：`quote-first` / `[未核实]` / V2 / 禁删断言（路由 B 探针 5 / 路由 C 题 4） | | |
| 4. Shell UTF-8 编码与日志权限 / 全局忽略生效（路由 B 探针 3） | | |
| 5. 子代理只读隔离与委派格式 / 权限核对（路由 B 探针 4 / 路由 C 题 3） | | |

## 3. 发现的问题、反例或阈值摩擦 / Findings & Friction

<!-- 描述漏触发、死锁、误拦截、跨平台脚本报错，或模型绕过规则的具体表现（已脱敏） -->

## 4. 建议改动 / Suggested Change (Optional)

<!-- 你调优后的阈值、触发词或最小 diff 建议 -->
