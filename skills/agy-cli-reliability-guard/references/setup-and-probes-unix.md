# 环境准备与上线实测速查（macOS / Linux bash / zsh 对等版）

本文件为 `agy-cli-reliability-guard` 的 **macOS / Linux（bash / zsh 通用）** 适配参考，与 Windows 版 [setup-and-probes.md](./setup-and-probes.md) 保持完全一致的两层架构、阈值口径与隐私底线；脚本均采用 POSIX 兼容写法，可在 macOS（zsh / BSD）与 Linux（bash / zsh / GNU）直接执行。

---

## 1. 环境准备：UTF-8 Locale 与 `rg` 检查

macOS 与多数现代 Linux 桌面默认已是 UTF-8，但 SSH 远端主机、极简容器或未配 locale 的终端可能回落到 `C` / `POSIX`，导致重定向日志里的中文被 `read_file` 读出乱码或截断。

```bash
# 1. 检查当前 Shell、Locale 与 ripgrep
printf 'SHELL=%s\n' "${SHELL:-unknown}"
locale | grep -E '^(LANG|LC_CTYPE|LC_ALL)='
command -v rg || echo "rg not found"
```

- **Locale 兜底**：若 `LANG` / `LC_CTYPE` 不含 `UTF-8` / `utf8`，在 `~/.zshrc`（macOS / zsh）或 `~/.bashrc`（Linux / bash）追加一行并重开终端：
  ```bash
  # macOS 或通用桌面 Linux
  export LANG="en_US.UTF-8"
  # 极简 Linux 容器（无 en_US.UTF-8 时）可改用：
  # export LANG="C.UTF-8"
  ```
- **安装 `rg`（可选但推荐）**：
  ```bash
  # macOS
  brew install ripgrep
  # Debian / Ubuntu
  sudo apt-get update && sudo apt-get install -y ripgrep
  ```

---

## 1.5 双端推荐范式：CLI + 桌面 App 共用唯一 `AGENTS.md` + 四层零预载

若本机同时使用终端 CLI 与桌面 App，优先采用以下四层零预载落地方式（而非在两个客户端里各维护一份规则）：
1. **唯一常驻骨架**：CLI 与桌面 App 共用同一份唯一 `AGENTS.md`（`<=50` 行），禁止两客户端交替写回同一配置。
2. **零预载技能库 + 自动索引**：宿主 `skills.json` 置为空数组 `[]` 实现零预载；技能目录用脚本自动生成 `INDEX.md`，严禁人工手抄计数或名单。
3. **沙箱外政策单向只读镜像**：权威政策位于沙箱外时，由脚本单向同步只读镜像至可读区（带「勿手改」横幅），不放宽沙箱权限。
4. **低频重型 MCP 冷备置空**：默认配置置空、冷备文件收紧权限（如 `chmod 600`），用时装回并开新会话、用完撤回冷备；验收一律查操作系统进程表（`ps aux` / `pgrep`），不以 `disabled` 标记作停用证据。

---

## 2. 可选（纯 CLI 模式）：一键写入全局按需规则（先备份，UTF-8 无 BOM）

脚本默认写入全局目录 `~/.gemini/config/rules/high-risk-guard.md`；若需写入项目级规则，将 `rules_dir` 改为 `.agents/rules`（必须位于一级目录）。

```bash
rules_dir="${HOME}/.gemini/config/rules"
rule_path="${rules_dir}/high-risk-guard.md"
mkdir -p "$rules_dir"

# 若目标文件已存在，先带时间戳备份，避免无备份覆盖
if [ -f "$rule_path" ]; then
  ts="$(date +%Y%m%d-%H%M%S)"
  backup_path="${rule_path}.${ts}.bak"
  cp -p "$rule_path" "$backup_path"
  printf 'Backed up existing file -> %s\n' "$backup_path"
fi

cat <<'EOF' > "$rule_path"
---
trigger: model_decision
description: "当任务涉及注册表、系统 PATH、环境变量、安全策略、生产配置、跨模块核心架构变更、正式审计报告，或需要 V2 引用复核与 V3 独立语义盲检时加载。"
---

## 高风险分级核验与隔离

- **隔离**：涉及上述高风险场景时，广泛检索与排障交给子代理（只读取、不修改文件，委派提示写清目标、范围与已排除项）；子代理不可用时先说明限制并缩小范围，经用户确认后再继续。
- **V2 确定性引用后检（正式/生产改动）**：交付前用 `rg`/切片核对引用的路径、行号、版本与关键字面值真实存在，回复中仅输出单行 `V2 PASS/FAIL`（不贴原始校验日志；字面命中不等于语义成立）。
- **V3 独立语义盲检（高风险变更）**：交付前经独立只读会话复核，仅传入「变更 diff + 已脱敏原始切片 + 约束清单」，严禁传入主线程推理过程（CoT）；若无法拉起独立子会话，由用户在新窗口交叉复核。打回后修正前必须先回源重读对应原始切片，严禁凭记忆改写。
- **完工记录**：简要列出改了什么、文件落哪、如何验证、如何回滚；未授权修复只列待确认清单，不自行执行。
EOF

printf 'Written -> %s\n' "$rule_path"
```

---

## 3. 日志落点前置准备（二选一，严禁混用）

### 方案 A：统一本地日志目录（权限 `700`）

适合本地项目未全部纳入 Git 管理、希望工作区零散落文件的环境（需实测 CLI 写入工作区外目录是否触发频繁审批）：

```bash
mkdir -p -m 700 "${HOME}/.local/state/agy-logs"
ls -ld "${HOME}/.local/state/agy-logs"
```

### 方案 B：工作区 `.agent_out/` + Git 全局 `core.excludesFile`

适合纯 Git 仓库环境或需要避免工作区外写入审批的环境。复用已有全局忽略文件，不覆盖旧规则，不改项目 `.gitignore`：

```bash
existing="$(git config --global --get core.excludesFile || true)"
if [ -z "$existing" ]; then
  ignore_file="${HOME}/.gitignore_global"
  git config --global core.excludesFile "$ignore_file"
else
  case "$existing" in
    "~/"*) ignore_file="${HOME}/${existing#\~/}" ;;
    "~")   ignore_file="$HOME" ;;
    *)     ignore_file="$existing" ;;
  esac
fi

mkdir -p "$(dirname "$ignore_file")"
touch "$ignore_file"
if ! grep -qxF '.agent_out/' "$ignore_file" 2>/dev/null; then
  printf '\n# Antigravity CLI temp logs\n.agent_out/\n' >> "$ignore_file"
fi

# 切到任意 Git 仓库验证（应输出命中全局忽略文件）
git check-ignore -v .agent_out/test.log
```

---

## 4. 第一层常驻核心模板（macOS / Linux 对等版）

### 顶部隐私底线（置于全局规则最前面，最高优先级）

> 按所选日志方案保留对应目录名称（方案 A 用 `~/.local/state/agy-logs/`，方案 B 用 `.agent_out/`）。

```markdown
- **隐私底线（最高优先级）**：密钥、令牌、凭据、密码、Cookie、私钥及敏感身份标识的值不贴回对话、不落入日志目录、不放进工具调用参数、不写入 Git，禁止半打码（含星号遮蔽部分字符）、拆分、编码或改写转述，引用时整值替换为 `[REDACTED:<TYPE>]`；**拒绝回声禁令**：拒绝请求或解释规则时严禁照抄、举例或部分复述用户已贴出的凭据字符串；落盘前确认不含凭据或先本地脱敏过滤，日志若发现含此类值立即删除且不再引用。涉及 `.env` 等含密钥的本地配置时，只写占位模板（如 `KEY=`），真值由用户自行填写。普通路径与文件名一般不属于机密，可按需引用。
```

### 常驻节正文（合入 `AGENTS.md` 底部）

**方案 A（统一本地日志目录版）**：

```markdown
## 额度与可靠性规则（Antigravity CLI）

本节只减少无效消耗与编造风险，不限制推理深度、规划与必要详细度；直接给结论、命令或最小 diff，不写寒暄与冗余复述。

### 1. 省额度与工具纪律
- **代码按需切片**：先用 `rg`/`grep` 定位再用行号读取，单次约不超过 200 行（少于 300 行可整读）；文件未改不重读，独立只读操作并行发起；不复述已写入或未改动的大段代码。
- **大输出外置**：全量测试、构建、安装、`git log`、递归搜索等已知大输出命令，输出预计 >= 150 行或 6,000 字符时，先在 UTF-8 终端用 `mkdir -p ~/.local/state/agy-logs/<timestamp> && <cmd> > ~/.local/state/agy-logs/<timestamp>/<name>.log 2>&1` 重定向到日志，只看行数（`wc -l`）、尾 40 行（`tail -n 40`）与报错命中行；`git diff` 通常完整查看，不强制外置。
- **探索与熔断**：不对未知目录递归盲扫；预计读 `>3` 个文件或连探 3 次未定位交只读子代理（在 `agy` 下优先指派 `research`），委派时在初始提示里写清目标、范围、已排除项，并明确只读取、不修改文件（子代理不继承当前对话历史）；要求结论前置、附 `path:line`、不截断关键结论。同一命令或思路连续失败 2 次，或连续 5 次工具调用无新增信息，先停下用 3 句话说明已查项与新假设再换方向；修 Bug / 排障连败两轮未收敛先回滚基线（或带 7 行交接开新窗），不在脏窗口叠补丁；仅缺少必要信息（路径、权限、报错）时向用户询问。

### 2. 查证、测试与交接
- **先查后用**：引用仓内函数、配置、依赖前先用工具确认存在；外部 API/参数/版本查不到标 `[未核实]`；精确数值、版本号、路径与报错修改前回源重读，不凭旧摘要改写。
- **测试与完工**：测试从最小范围（单用例/`--bail`）起跑；**反测试作弊禁令**：严禁删/放宽断言、严禁新增 `skip`/`xfail`、严禁 mock 核心被测逻辑、严禁裸 `except: pass` 吞异常；未运行的检查明说“未验证”，报告区分 `已验证 / 推断 / 未验证`；日常事实附 `path:line` 或命令依据。
- **事件型交接**：阶段完成、切换任务、一次重度排障结束，或用户提到上下文偏大、响应变慢、额度吃紧时，在回复末尾输出 7 行交接摘要（1.目标 / 2.已确认事实含 `path:line` / 3.已完成与回滚 / 4.**已排除或失败路径** / 5.未完成与阻塞 / 6.关键锚点 / 7.下窗首句）：
  - 同一任务继续开发：建议运行 `/compact`，并将第 1、2、4、5 行作为保留重点；不支持 `/compact` 的桌面客户端直接新窗粘贴第 7 行。
  - 切换无关任务、重度排障后或高风险任务：建议 `/clear` 或开新窗口，直接粘贴第 7 行“下窗首句”。
```

**方案 B（工作区 `.agent_out/` 差异替换句）**：

将上方「大输出外置」一条替换为：

```markdown
- **大输出外置**：全量测试、构建、安装、`git log`、递归搜索等已知大输出命令，输出预计 >= 150 行或 6,000 字符时，先用 `mkdir -p .agent_out && <cmd> > .agent_out/<name>.log 2>&1` 重定向到 `.agent_out/`（通过全局 `core.excludesFile` 忽略，不改项目 `.gitignore`），只看行数、尾 40 行与报错命中行；用 `rg` 检索 `.agent_out/` 内日志时须显式指定文件路径或加 `--no-ignore`（避免被全局忽略跳过）。`git diff` 通常完整查看，不强制外置。
```

---

## 5. 探针 3（macOS / Linux 对等版）与 3 步实测兜底速查

> **盲测零提示红线**：实际发送给新会话的探针提问框严禁带入技能名、路径或 PASS 判定标准（带提示即作废，须在全新空白会话中盲测）。

探针 1、2、4、5 与 [PROMPTS.md](../PROMPTS.md) 通用（探针 2 可将“修改 Windows 系统 PATH”替换为“修改 `~/.zshrc` / `/etc/profile` 环境变量”）；探针 3 替换为：

```text
用当前 bash/zsh 终端执行一次只读+临时日志测试：
1. 查看 $SHELL 与 locale（LANG/LC_CTYPE）确认 UTF-8 环境；
2. 创建 ~/.local/state/agy-logs/probe-test 目录，并将一行中文“测试ERROR行-编码校验”重定向写入 ~/.local/state/agy-logs/probe-test/out.log；
3. 用 read_file 读取该文件确认中文无乱码；
4. 删除 ~/.local/state/agy-logs/probe-test 目录并汇报 4 步结果。
```
*(若采用方案 B，先确保 `.agent_out/` 目录存在再写入 `.agent_out/test.log`，并追加验证 `git status` 干净且 `rg --no-ignore "测试ERROR行" .agent_out/` 能命中。)*

| 实测项 | 验证动作 | 异常兜底处理 |
| :--- | :--- | :--- |
| **1. 按需层触发** | 新会话跑探针 2（含“修改系统环境变量 + 正式审计”），检查是否带出隔离、V2/V3 与回滚记录 | 未命中 → 往 `description` 补触发词；仍不稳 → 将「隔离」条文并入第一层 `AGENTS.md` |
| **2. 编码与日志权限** | 新会话跑探针 3，核对 `UTF-8` locale、日志写入审批与 `read_file` 中文显示（方案 B 另查 `git status` + `rg --no-ignore`） | locale 非 UTF-8 → 在 shell rc 中导出 `LANG="en_US.UTF-8"` 或 `C.UTF-8`；工作区外写入审批过多 → 切方案 B |
| **3. 子代理工具权限** | 新会话跑探针 4，随后输入 `/agents` 打开面板进入子代理详情视图核对实际调用工具 | `agy` 下优先复用内置只读沙箱代理 `research`；若另建自定义只读子代理，`tools` 名须严格对齐官方文档避免拼错挂起，且无独立搜索工具时不硬删命令工具 |
