# Clear Work Skills

把工作想清楚，也把工作说清楚。使用时只需调用 **`$clear-work`**：它会按需求选择简短进展或完整汇报的做法。

## 技能结构

| 层次 | 技能 | 用途 |
| --- | --- | --- |
| 总入口 | [`clear-work`](skills/clear-work/SKILL.md) | 看表达对象和交付形式，选择合适的子技能 |
| 子技能 | [`work-progress-brief`](skills/work-progress-brief/SKILL.md) | 用一段短文讲清工作的目的、进展、证据边界与下一步，默认约 100 字 |
| 子技能 | [`work-report-storytelling`](skills/work-report-storytelling/SKILL.md) | 把多项工作组织成完整汇报：总判断、逐页目的、图形、口播及提词 |

两个子技能都能显式调用，但默认自动选择由总入口负责。做一段工作进展时不会自动生成 PPT；准备答辩时也不会仅把工作缩写成一段话。它们使用同一组事实与成果状态，避免将实验、预研或预期收益写成已交付的结果。

## 使用

```text
用 $clear-work，根据这些工作记录，给不熟悉项目的同事写一段100字以内的进展。
```

```text
用 $clear-work，根据我的材料和现有PPT模板，先整理转正答辩的主线与每页目的，再按需要做图、写口播和修改PPT。
```

对于完整汇报，它先确定听众应当带走的判断，查清哪些证据足以支撑判断，再安排页面。图形用于说明关系：全景图讲工作范围，对比图讲迭代，架构图配实际证据讲设计能力。页面呈现结论和证据，口播解释它们为何重要，提词用于现场恢复思路。具体方法和图形示例在完整汇报子技能的 [`references/`](skills/work-report-storytelling/references/) 中。

## 安装

三个技能都要放在同一个 Codex 技能目录下，以便总入口读取相邻的子技能。这个仓库中的技能是文本指令，不需要额外安装 Python 或 npm 依赖。

```bash
git clone https://github.com/Xiaoye119/clear-work-skills.git
mkdir -p ~/.codex/skills
cp -R clear-work-skills/skills/clear-work clear-work-skills/skills/work-progress-brief clear-work-skills/skills/work-report-storytelling ~/.codex/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/Xiaoye119/clear-work-skills.git
$skillDir = Join-Path $env:USERPROFILE '.codex/skills'
New-Item -ItemType Directory -Force -Path $skillDir | Out-Null
Copy-Item -Path 'clear-work-skills/skills/clear-work', 'clear-work-skills/skills/work-progress-brief', 'clear-work-skills/skills/work-report-storytelling' -Destination $skillDir -Recurse
```

如果设置了 `CODEX_HOME`，将目标换成它的 `skills/`。已安装同名技能时先比较个人修改再更新。让客户端重新加载技能，必要时开启新会话，然后调用 `$clear-work`。

## 范围与后续方向

目前只有上面两个子技能。论文阅读分享、技术方案对齐等主题可以在出现真实使用需求后增加；当前不宣称已经具备这些独立流程。

本仓库只保存可复用的方法，不包含某位员工的内部材料、公司截图或专属 PPT 模板。真实案例可以提供脱敏材料、预期读者和不满意的输出，以便针对性改进技能。
