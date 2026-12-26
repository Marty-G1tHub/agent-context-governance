# Changelog

All notable changes to this project will be documented in this file.

## [v0.2.0] - 2026-12-27

License alignment, zero-preload layered governance, formal-mode isolation scoping, and Route B dual-client upgrade:

- **MIT + NO CLAUDE (`MITNC-1.0`) relicensing & documentation alignment (#1, #4)**: Relicensed repository under `MITNC-1.0` (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`) and removed all 15 non-license parallel recommendations/adaptations referencing excluded products or filenames across `README.md`, `README.en.md`, `CONTEXT-GOVERNANCE-GUIDE.md`, `skills/agy-cli-reliability-guard` (`SKILL.md`, `CONTRACT.md`), and `.github/ISSUE_TEMPLATE/probe-report.md`, while preserving `LICENSE`, bilingual License exclusion notices, and `v0.1.0` changelog history; synced GitHub repository description.
- **Zero-preload layered governance & 10 AI usage iron laws (#2, #4)**: Added cross-host 4-tier zero-preload, one-way read-only policy mirrors, zero-hint blind probes, and anti-drift checks to `skills/agent-context-engineering/SKILL.md`; added §11–§12b (rule admission, staleness check, explicit conflict surfacing, negative-fact tombstones), §13 (10 AI usage iron laws + static/dynamic governance), and §14 (zero-preload & anti-drift increments) to `skills/waste-and-fabrication-guard/SKILL.md` and synced cherry-pickable lines in `references/patch-lines.md`.
- **Formal-mode isolation scoping (#3, #4)**: Scoped the `agent-context-engineering` Isolate cumulative counter (`<=3` ops / `<=3` files) strictly to formal mode (formal deliverables, audits, security, production config/code changes) so lightweight single-step daily tasks run directly in the main window, aligned across Core Architecture, Workflow §3(2), and Gotchas.
- **Route B (`skills/agy-cli-reliability-guard`) dual-client & reliability upgrade (#4)**:
  - Privacy: Added the no-echo ban (never copy, quote, or partially repeat user-pasted credentials when refusing or explaining rules) and pre-persistence credential check / local redaction filter; eliminated all prefix/asterisk-masked example secret strings across Route A & Route B specs and probes (aligned with `waste-and-fabrication-guard` §14).
  - Architecture: Added the recommended CLI + Desktop App dual-client shared single `AGENTS.md` (`<=50` lines) + 4-tier zero-preload paradigm (empty-array `skills.json`, script-generated `INDEX.md` with no manual counts, one-way read-only mirrors for out-of-sandbox policies, cold-standby MCP with process-table verification, no alternating writes to the same config), retaining `rules/high-risk-guard.md` as an optional CLI-only mode.
  - Engineering, testing & probes: Added `>3`-file / 3-consecutive-probe read-only subagent delegation, 2-round failure baseline rollback (or fresh window with 7-line handoff), full anti-test-cheating ban (no deleting/weakening assertions, no adding `skip`/`xfail`, no mocking core logic under test, no bare `except: pass`), direct Line-7 fresh-window paste for desktop clients without `/compact`, and the zero-hint blind probe rule (probes containing skill names, paths, or PASS criteria are invalid).
- **Release metadata alignment (#4)**: Updated version markers to `v0.2.0` in `README.md`, `README.en.md`, and `.github/ISSUE_TEMPLATE/probe-report.md`, and synced the English three-skill overview table in `README.en.md`.

## [v0.1.0] - 2026-12-20

Initial public evaluation release of `agent-context-governance`:

- **`CONTEXT-GOVERNANCE-GUIDE.md`**: Layered 3-route decision guide (Route A controllable multi-agent workspaces, Route B terminal Coding CLIs, Route C lightweight chat Agents), 5-dimension SSOT conflict table, and progressive-loading universal routing prompt.
- **`skills/agent-context-engineering`**: 4-tier memory budgets (L0/L1/L2/L3), bidirectional fail-closed Ingress/Output privacy gate, separated Payload/Manifest with streaming 64-hex SHA-256 verification, Write/Select/Compress/Isolate architecture, V1/V2/V3 anti-hallucination verification, and Phase 1–3 local tool `CONTRACT.md`.
- **`skills/waste-and-fabrication-guard`**: Cherry-pickable `AGENTS.md` hardening patches (anti-throttling hard line, transformed-secret parity, scanner-failure downgrade, progressive-disclosure reload, quote-first, `FAIL` blocks delivery, CoVe blind check) plus 7-rule coding execution discipline.
- **`skills/agy-cli-reliability-guard`**: Zero-dependency two-tier baseline for Antigravity CLI (`agy`), Claude Code, and Codex (Layer 1 always-on core + Layer 2 `trigger: model_decision` high-risk guard), aligned with official Antigravity customization & subagent behavior (`research` read-only subagent, `rules/` flat scan, 20K/24KB limits), cross-platform PowerShell 7 & bash/zsh setup scripts, and 5 post-install verification probes.
- **Privacy & repo hygiene**: `.githooks/pre-commit` secret/email gate, `.gitattributes` LF enforcement, bilingual READMEs, and GitHub Probe & Evaluation Report Issue template.
