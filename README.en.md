# agent-context-governance

[中文](./README.md) | **English**

Layered **context engineering, anti-hallucination, and reliability governance skills** for AI Agents and terminal Coding CLIs (`AGENTS.md` / `GEMINI.md`).

This suite targets exactly two goals: **cutting wasted context consumption and reducing fabrication/overreach risk**—under one non-negotiable hard line: **never cap reasoning depth, planning, or necessary detail to save quota**.

> Public evaluation release (`v0.2.0`). Test these skills in your own Agent or Coding CLI workflow and share probe results, counterexamples, or threshold feedback via [Open a Probe Report Issue](../../issues/new?template=probe-report.md) (template source: [probe-report.md](./.github/ISSUE_TEMPLATE/probe-report.md)) or PRs.

---

## Three-Skill Layered Overview

The three skills are structured by host controllability and footprint. **Do not blindly stack all three into one rules file.** See [CONTEXT-GOVERNANCE-GUIDE.md](./CONTEXT-GOVERNANCE-GUIDE.md) for routing rules, SSOT conflict checks, and the universal prompt.

| Skill | Role | Best Fit | Core Mechanisms & Conventions | Entry |
| :--- | :--- | :--- | :--- | :--- |
| **agent-context-engineering** | Full architecture baseline + Phase 1–3 local tool contracts | Controllable multi-agent workspaces (custom orchestrators or environments where you build local middleware/verifiers) | 4-tier memory budgets (L0 `<=2,500 tokens`, L1 60%/75%), bidirectional Ingress/Output privacy firewall (fail-closed), separated Payload/Manifest + 64-hex SHA-256, Write/Select/Compress/Isolate (40-line offload / formal-mode 3-op pre-isolation), V1/V2/V3 verification, 4-tier zero-preload & anti-drift blind probe increments | [README](./skills/agent-context-engineering/README.md) · [SKILL](./skills/agent-context-engineering/SKILL.md) · [CONTRACT](./skills/agent-context-engineering/CONTRACT.md) |
| **waste-and-fabrication-guard** | Modular patch pack + execution discipline (cherry-pickable) | Incremental hardening for any `AGENTS.md`, or standalone for lightweight Agents | Anti-throttling hard line, transformed-secret parity (half-mask/split/encode/paraphrase), scanner-failure downgrade, progressive disclosure reload, quote-first, `FAIL` blocks delivery, CoVe blind check, 7-rule coding execution discipline, §11–§12b rule admission/staleness/conflict/negative-fact tombstones, §13 AI usage iron laws, §14 zero-preload & anti-drift increments | [README](./skills/waste-and-fabrication-guard/README.md) · [SKILL](./skills/waste-and-fabrication-guard/SKILL.md) · [CONTRACT](./skills/waste-and-fabrication-guard/CONTRACT.md) |
| **agy-cli-reliability-guard** | Coding CLI / dual-client lightweight baseline (zero external deps) | Antigravity CLI (`agy`), Codex, Cursor, compatible terminal Coding CLIs, and CLI + Desktop App dual-client setups | Recommended CLI + Desktop App shared single `AGENTS.md` (`<=50` lines) + 4-tier zero-preload paradigm (empty-array `skills.json`, script-generated `INDEX.md`, one-way read-only policy mirrors, cold-standby MCP verified via process table), retaining Layer 2 on-demand high-risk guard (`trigger: model_decision`, V2/V3) as optional CLI-only mode; no-echo privacy ban, 200/300-line slices, 150-line offload, `>3`-file/3-probe subagent delegation, 2-round failure rollback, full anti-test-cheating ban, and cross-platform PowerShell 7 & bash/zsh scripts | [README](./skills/agy-cli-reliability-guard/README.md) · [SKILL](./skills/agy-cli-reliability-guard/SKILL.md) · [CONTRACT](./skills/agy-cli-reliability-guard/CONTRACT.md) |

---

## Quick Start (3 Steps)

1. **Clone locally and pick one route** from [CONTEXT-GOVERNANCE-GUIDE.md](./CONTEXT-GOVERNANCE-GUIDE.md) (cloning locally avoids sandboxed CLIs failing to fetch nested reference files over the network):
   ```bash
   git clone https://github.com/Marty-G1tHub/agent-context-governance.git
   ```
   - **Route A (Controllable multi-agent workspace)**: `agent-context-engineering` baseline + deduplicated patches from `waste-and-fabrication-guard`.
   - **Route B (Terminal Coding CLI)**: `agy-cli-reliability-guard` two-tier baseline + non-conflicting patches from `waste-and-fabrication-guard` (do **not** mix in 40-line offload or 3-op isolation).
   - **Route C (Lightweight / closed chat Agent)**: Minimal `waste-and-fabrication-guard` set only.
2. **Merge incrementally with progressive loading & backup**: Copy the universal routing prompt in Section 4 of [CONTEXT-GOVERNANCE-GUIDE.md](./CONTEXT-GOVERNANCE-GUIDE.md) to any file-capable AI so it loads **only the chosen route's skill & `references/` templates** and runs read-only baseline audit → SSOT conflict resolution → timestamped backup → incremental write.
3. **Verify in a fresh session**: Run the 2–5 short probe questions from the corresponding `PROMPTS.md` in a brand-new session to confirm rules actually loaded without threshold deadlocks.

---

## Honest Boundaries & Evaluation Call

This suite enforces a **Two-Scorecard Principle**: passing specification checks does **not** mean runtime middleware or 100% model compliance is achieved. Numeric thresholds (40 lines, 150 lines, 3 ops, 2 failures) are explicitly marked as **local conventions, not industry benchmarks**.

We welcome field reports via [Open a Probe & Evaluation Report](../../issues/new?template=probe-report.md)—especially:
- Real probe passes, failures, or `model_decision` missed triggers across Antigravity CLI / Codex / Cursor / custom Agents;
- Transformed-secret bypass counterexamples;
- Threshold tuning and cross-platform shell compatibility notes.

> Note: Core skill specifications (`SKILL.md` / `CONTRACT.md` / `PROMPTS.md`) are currently authored in Chinese with English technical identifiers and key-phrase equivalents in `waste-and-fabrication-guard/references/patch-lines.md`.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE) (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`)

MIT-style terms for everyone except Anthropic, PBC, its affiliates, personnel acting on its behalf, and Anthropic-operated crawlers, training/evaluation pipelines, models, and products (including Claude and Claude Code). No license or right of any kind is granted to any Excluded Party, and all text-and-data-mining rights are expressly reserved.
