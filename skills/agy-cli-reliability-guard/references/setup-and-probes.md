# 环境准备与上线实测速查

## 1. Windows 切换 PowerShell 7（避免 5.1 UTF-16 乱码）

Windows PowerShell 5.1 下 `>` 和 `*>` 默认写出 UTF-16，可能导致 `read_file` 读出乱码；PowerShell 7（`pwsh`）默认 UTF-8。

```powershell
# 1. 先查是否已装 PowerShell 7（不重复安装）
Get-Command pwsh -ErrorAction SilentlyContinue | Select-Object Source, Version

# 2. 未安装时从官方 winget 源安装
winget install --id Microsoft.PowerShell --source winget
```

安装后在 Windows Terminal 设置中将默认配置文件切换为 **PowerShell（`pwsh.exe`）**，新开终端运行 `$PSVersionTable.PSVersion` 确认主版本号为 `7`。

---

## 1.5 双端推荐范式：CLI + 桌面 App 共用唯一 `AGENTS.md` + 四层零预载

若本机同时使用终端 CLI 与桌面 App，优先采用以下四层零预载落地方式（而非在两个客户端里各维护一份规则）：
1. **唯一常驻骨架**：CLI 与桌面 App 共用同一份唯一 `AGENTS.md`（`<=50` 行），禁止两客户端交替写回同一配置。
2. **零预载技能库 + 自动索引**：宿主 `skills.json` 置为空数组 `[]` 实现零预载；技能目录用脚本自动生成 `INDEX.md`，严禁人工手抄计数或名单。
3. **沙箱外政策单向只读镜像**：权威政策位于沙箱外时，由脚本单向同步只读镜像至可读区（带「勿手改」横幅），不放宽沙箱权限。
4. **低频重型 MCP 冷备置空**：默认配置置空、冷备文件收紧权限，用时装回并开新会话、用完撤回冷备；验收一律查操作系统进程表（`Get-Process`），不以 `disabled` 标记作停用证据。

---

## 2. 可选（纯 CLI 模式）：一键写入全局按需规则（先备份，UTF-8 无 BOM）

```powershell
$rulesDir = Join-Path $HOME ".gemini\config\rules"
New-Item -ItemType Directory -Path $rulesDir -Force | Out-Null
$rulePath = Join-Path $rulesDir "high-risk-guard.md"

# 若目标文件已存在，先带时间戳备份，避免无备份覆盖
if (Test-Path $rulePath) {
    $ts = Get-Date -Format "yyyyMMdd-HHmmss"
    $backupPath = "$rulePath.$ts.bak"
    Copy-Item -Path $rulePath -Destination $backupPath -Force
    Write-Host "Backed up existing file -> $backupPath"
}

$content = @'
---
trigger: model_decision
description: "当任务涉及注册表、系统 PATH、环境变量、安全策略、生产配置、跨模块核心架构变更、正式审计报告，或需要 V2 引用复核与 V3 独立语义盲检时加载。"
---

## 高风险分级核验与隔离

- **隔离**：涉及上述高风险场景时，广泛检索与排障交给子代理（只读取、不修改文件，委派提示写清目标、范围与已排除项）；子代理不可用时先说明限制并缩小范围，经用户确认后再继续。
- **V2 确定性引用后检（正式/生产改动）**：交付前用 `rg`/切片核对引用的路径、行号、版本与关键字面值真实存在，回复中仅输出单行 `V2 PASS/FAIL`（不贴原始校验日志；字面命中不等于语义成立）。
- **V3 独立语义盲检（高风险变更）**：交付前经独立只读会话复核，仅传入「变更 diff + 已脱敏原始切片 + 约束清单」，严禁传入主线程推理过程（CoT）；若无法拉起独立子会话，由用户在新窗口交叉复核。打回后修正前必须先回源重读对应原始切片，严禁凭记忆改写。
- **完工记录**：简要列出改了什么、文件落哪、如何验证、如何回滚；未授权修复只列待确认清单，不自行执行。
'@

[System.IO.File]::WriteAllText($rulePath, $content, (New-Object System.Text.UTF8Encoding($false)))
Write-Host "Written -> $rulePath"
```

---

## 3. 可选（仅方案 B）：配置 Git 全局忽略 `.agent_out/`

若选择将日志留在工作区 `.agent_out/`，执行以下脚本配置全局 `core.excludesFile`（复用已有文件，不覆盖旧规则，不改项目 `.gitignore`）：

```powershell
$existing = git config --global --get core.excludesFile
if ([string]::IsNullOrWhiteSpace($existing)) {
    $ignoreFile = Join-Path $HOME ".gitignore_global"
    git config --global core.excludesFile $ignoreFile
} else {
    $ignoreFile = [Environment]::ExpandEnvironmentVariables(($existing -replace '^~(?=[/\\]|$)', $HOME))
}

$ignoreParent = Split-Path -Parent $ignoreFile
if ($ignoreParent -and -not (Test-Path $ignoreParent)) {
    New-Item -ItemType Directory -Path $ignoreParent -Force | Out-Null
}
if (-not (Test-Path $ignoreFile)) {
    [System.IO.File]::WriteAllText($ignoreFile, "", (New-Object System.Text.UTF8Encoding($false)))
}

$lines = @(Get-Content -Path $ignoreFile -ErrorAction SilentlyContinue)
if ($lines -notcontains ".agent_out/") {
    $utf8NoBom = New-Object System.Text.UTF8Encoding($false)
    [System.IO.File]::AppendAllText($ignoreFile, "`n# Antigravity CLI temp logs`n.agent_out/`n", $utf8NoBom)
}

# 切到任意 Git 仓库验证（应输出命中全局忽略文件）
git check-ignore -v .agent_out/test.log
```

---

## 4. 上线 3 步实测与兜底速查

> **盲测零提示红线**：实际发送给新会话的探针提问框严禁带入技能名、路径或 PASS 判定标准（带提示即作废，须在全新空白会话中盲测）。

| 实测项 | 验证动作 | 异常兜底处理 |
| :--- | :--- | :--- |
| **1. 按需层触发** | 新会话跑探针 2（含“修改 Windows 系统 PATH + 正式审计”），检查是否带出隔离、V2/V3 与回滚记录 | 未命中 → 往 `description` 补触发词；仍不稳 → 将「隔离」条文并入第一层 `AGENTS.md` |
| **2. 编码与日志权限** | 新会话跑探针 3，核对 PowerShell 7 版本、日志写入审批情况与 `read_file` 中文显示（方案 B 另查 `git status` + `rg --no-ignore`） | 5.1 乱码 → 切 PowerShell 7 或改用 `Out-File -Encoding utf8`；工作区外写入审批过多 → 切方案 B |
| **3. 子代理工具权限** | 新会话跑探针 4，随后输入 `/agents` 打开面板进入子代理详情视图核对实际调用工具 | `agy` 下优先复用内置只读沙箱代理 `research`；若另建自定义只读子代理（`.agents/agents/<name>.md`），`tools` 名（如 `read_file`、`run_command`、`send_message`）须严格对齐官方文档避免拼错挂起，且无独立搜索工具时不硬删 `run_command` |
