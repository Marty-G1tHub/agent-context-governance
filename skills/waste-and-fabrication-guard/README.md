# waste-and-fabrication-guard

给 agent 常驻规则文件（如 `AGENTS.md`）用的增量补丁条文。目标只有两个：
减少无效上下文消耗，减少编造风险。不限制推理深度、规划和必要输出详细度。

## 文件

```
waste-and-fabrication-guard/
├── SKILL.md                          # 技能正文，触发时加载
├── README.md                         # 本文件，给人看的说明
├── CONTRACT.md                       # 合入时的输入、输出与判定约定
├── PROMPTS.md                        # 给人复制的提示词，不随技能加载
└── references/
    ├── patch-lines.md                # 12 处增补逐条原文与 7 条编码执行纪律实验溯源
    └── evidence-and-limits.md        # 证据口径、代价与未验证项
```

## 怎么用

1. 先读 [SKILL.md](./SKILL.md)，逐条判断哪些适用于自己的常驻规则文件。
2. 增量合入选中的条文，不整份替换；合入前备份，合入后重算字节与哈希。
3. 机制代码（引用校验器、隔离账本、简报检查）没有接入时，条文只是纪律，
   不要对外声称具备对应能力。
4. 平台做不到的（中间件、占用仪表、权限强制）如实标注为平台限制。

## 与相邻技能的关系

三份上下文治理技能的分层路由与防冲突规则见总导航 [CONTEXT-GOVERNANCE-GUIDE.md](../../CONTEXT-GOVERNANCE-GUIDE.md)：

- [agent-context-engineering](../agent-context-engineering/SKILL.md)：
  完整的上下文工程体系（分层预算、四件套、三层验收）。本技能是它之后
  一轮对照实验保留下来的增补条文与 7 条编码执行纪律，体积小，可按条去重合入可控多代理工作区，或单独合入轻量常驻文件。
- [agy-cli-reliability-guard](../agy-cli-reliability-guard/SKILL.md)：
  面向 `agy` 及半封闭终端 Coding CLI 的两层实战基座（150 行外置、事件型交接，已内置大部分编码执行纪律）。在 `agy` 环境下仅抽取本技能不冲突的补强条目（如 quote-first、渐进披露补载、CoVe 盲检措辞），严禁用本技能的 40 行/3 次示例或 `.agent_out/` 覆盖基座口径。
- **一手来源核查类工作流**：本技能的 quote-first 是常驻条文版，具体外部查证动作可配合各自的一手来源核查流程执行。

## 代价

原实验中 12 处增补净增 825 B 常驻文本（基线 8,203 B，+10.1%）。
换来的是查证与防截断、防漏载，不是省额度；小任务尾部会更吃亏。
只想收最稳的两条，可只取 quote-first 与引用校验 FAIL 阻断。
