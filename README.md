# Agent Skills

[buddy-handoff](skills/buddy-handoff/SKILL.md) 把当前对话里讨论好的一项需求整理成 Markdown 交接文档，并给出一段可以直接发给接手方的开场指令。

比如，你在 Codex 里确定了改动范围，想交给 WorkBuddy 或 Trae 实施。接手方读完文档就能知道哪些改动已经确认、哪些还要问、完成后要交付什么证据。你可以把开发反馈带回 Codex，按同一份需求验收。

## 安装到 Codex

准备好 Git 和带有 `npx` 的 Node.js。下面两种安装范围选一种即可。

**所有项目都能用**

```sh
npx skills@latest add xjbunane/agent-skills --skill buddy-handoff -a codex -g -y
```

**只在当前项目使用**，请在项目根目录执行。

```sh
npx skills@latest add xjbunane/agent-skills --skill buddy-handoff -a codex -y
```

如果你已经手动把 `.agents/skills/buddy-handoff` 链接到本地源码，请跳过安装，直接用 Git 更新源码。

## 使用 buddy-handoff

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

按最初的安装范围选择一条命令，只更新 `buddy-handoff`。

| 安装范围 | 更新命令 |
| --- | --- |
| 全局 | `npx skills@latest update buddy-handoff -g` |
| 当前项目 | 在项目根目录执行 `npx skills@latest update buddy-handoff -p` |

如果手动链接到了本地源码，在 `agent-skills` 仓库中执行 `git pull --ff-only` 即可。保留现有符号链接，无需重新安装。

更多选项见 [Skills CLI 命令参考](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)。
