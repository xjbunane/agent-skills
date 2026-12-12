# Agent Skills

[buddy-handoff](skills/buddy-handoff/SKILL.md) 把当前对话里讨论好的一项需求整理成 Markdown 交接文档，并给出一段可以直接发给接手方的开场指令。

比如，你在 Codex 里确定了改动范围，想交给 WorkBuddy 或 Trae 实施。接手方读完文档就能知道哪些改动已经确认、哪些还要问、完成后要交付什么证据。你可以把开发反馈带回 Codex，按同一份需求验收。

## 安装到 Codex

| 方式 | 适用场景 | 更新方式 |
| --- | --- | --- |
| npx 安装 | 直接使用技能，可选全局或项目范围 | `npx skills@latest update` |
| Git + 符号链接 | 本地维护技能，修改直接进入 Git 工作区 | `git pull --ff-only` |

同一安装位置选一种方式。已有源码链接时，跳过 npx 安装和更新。

### 方式一 · npx 安装

准备好 Git 和带有 `npx` 的 Node.js。下面两种安装范围选一种即可。

**所有项目都能用**

```sh
npx skills@latest add xjbunane/agent-skills --skill buddy-handoff -a codex -g -y
```

**只在当前项目使用**，请在项目根目录执行。

```sh
npx skills@latest add xjbunane/agent-skills --skill buddy-handoff -a codex -y
```

### 方式二 · Git + 符号链接

这种方式只需要 Git 和系统的链接命令。Codex 通过用户目录下的链接读取仓库中的 `skills/buddy-handoff`，所有项目都能使用。

在计划长期存放源码的位置克隆仓库。已有本地仓库时，直接进入仓库根目录。

```sh
git clone https://github.com/xjbunane/agent-skills.git
cd agent-skills
```

**已有安装时**，先检查 `~/.agents/skills/buddy-handoff`。如果已经指向当前源码，只需验证链接。如果是普通目录，先将它完整备份到技能目录之外，例如 `~/.agents/skill-backups/buddy-handoff-日期/`，核对本地改动后再移走原目录。若是其他链接，先确认目标，保留目标源码。以下命令遇到同名入口会停止。

#### Windows PowerShell

在仓库根目录执行。若系统提示缺少创建符号链接的权限，可启用 Windows 开发人员模式，或使用管理员 PowerShell。

```powershell
$source = (Resolve-Path -LiteralPath './skills/buddy-handoff' -ErrorAction Stop).Path
$skillsDir = Join-Path $HOME '.agents/skills'
$link = Join-Path $skillsDir 'buddy-handoff'
New-Item -ItemType Directory -Path $skillsDir -Force | Out-Null
if (Get-Item -LiteralPath $link -Force -ErrorAction SilentlyContinue) {
    throw "已有安装，请先检查 $link"
}
New-Item -ItemType SymbolicLink -Path $link -Target $source
```

验证时，`LinkType` 应为 `SymbolicLink`，`Target` 应指向仓库中的技能目录，最后一行应返回 `True`。

```powershell
Get-Item -LiteralPath "$HOME/.agents/skills/buddy-handoff" | Format-List LinkType, Target
Test-Path -LiteralPath "$HOME/.agents/skills/buddy-handoff/SKILL.md" -PathType Leaf
```

#### macOS / Linux

在仓库根目录执行。

```sh
source_dir="$(pwd -P)/skills/buddy-handoff"
link="$HOME/.agents/skills/buddy-handoff"
if [ -e "$link" ] || [ -L "$link" ]; then
    echo "已有安装，请先检查 $link"
elif [ -f "$source_dir/SKILL.md" ]; then
    mkdir -p "$HOME/.agents/skills" && ln -s "$source_dir" "$link"
else
    echo "请在 agent-skills 仓库根目录执行"
fi
```

验证时应显示仓库中的技能目录，并输出 `SKILL.md 可读`。

```sh
readlink "$HOME/.agents/skills/buddy-handoff"
test -r "$HOME/.agents/skills/buddy-handoff/SKILL.md" && echo "SKILL.md 可读"
```

## 使用 buddy-handoff

常用回复和各阶段可复制的话术见 [buddy-handoff 使用速查](docs/buddy-handoff-usage.md)。

### 1. 在原对话里生成交接文档

如果改动一句话就能说清，直接交给一个 agent 通常更省事。需要把多轮讨论、已确认的边界或复杂的验证条件带给接手方时，就适合用 `buddy-handoff`。所有任务共用一份模板，按需展开，无需选择模式。

在 Codex 中手动调用 `$buddy-handoff`。例如，确认了导出指南的改动后，可以这样提要求。

```text
$buddy-handoff 把刚才确认的导出指南改动交给 WorkBuddy。
只把“字段说明”表里的“下单日期”改为“下单时间”，示例和其他内容保持原样。
```

每项需求有自己的目录。首次交接只生成 `交接-v1.md`。后续即使跨天调整，也沿用原目录。下面是两项需求并行时的例子，第一项已经变更过一次。

```text
.scratch/handoff/
├── 2026-12-11-1520-export-doc/
│   ├── 交接-v1.md
│   ├── 交接-v2.md
│   ├── 开发反馈.md
│   └── 表格预览-v2.png
└── 2026-12-12-0910-order-filter/
    └── 交接-v1.md
```

可以指定其他存放目录。在新会话里继续同一需求时，给出原目录或交接文档路径即可。

生成交接文档不会自动启动开发或验收。已确认的范围随文档交接，换一个 agent 也能沿用。文档会单独标明待确认的部分。如果整项需求都待确认，生成的就是草案。

### 2. 把任务交给实施方

把生成的开场指令发给接手方，并确保它能读到交接文档。跨工作区时，一并发送文档并调整指令中的路径。接手方无需安装这个技能。

完成后，实施方按文档约定记录实际改动、验证命令、结果和未验证项。各轮反馈和验收结论按交接版本追加到同一份 `开发反馈.md`。普通返修沿用原版本，截图等中间材料按需放在同目录。无法写入文件时，可直接在回复中提供反馈。

### 3. 带回开发反馈，发起验收

把交接文档和开发反馈提供给验收方，并让它访问实际改动。下面这段话可以直接用于验收。

```text
请按交接文档逐项核对实际 diff 和开发反馈中的验证证据。
确认只有指定表格中的字段名发生变化，注明交接版本，把结论追加到开发反馈。
如需返修，沿用原问题编号并保留历史裁决。
```

[查看交接示例](skills/buddy-handoff/assets/example-handoff.md) · [查看交接模板](skills/buddy-handoff/assets/handoff-template.md)

## 更新

**npx 安装**按最初的安装范围选择一条命令，只更新 `buddy-handoff`。

| 安装范围 | 更新命令 |
| --- | --- |
| 全局 | `npx skills@latest update buddy-handoff -g` |
| 当前项目 | 在项目根目录执行 `npx skills@latest update buddy-handoff -p` |

**源码符号链接**在 `agent-skills` 仓库根目录执行以下命令。先检查并保存本地改动，再拉取整个仓库的更新。

```sh
git status --short
git pull --ff-only
```

仓库路径保持不变时，原链接继续生效。若移动了仓库，请重新建立指向新位置的链接。

更多选项见 [Skills CLI 命令参考](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)。
