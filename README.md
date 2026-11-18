# plot style

从 Origin 工程提取的个人科研绘图风格。Skill 提供画布与绘图区尺寸、轴标题格式、字体、线条和配色参数。图表类型按数据和绘图目标选择。

将整个 [`plot-style`](plot-style/) 文件夹放进你的 Agent 的 Skill 目录，保留其中的文件结构。

| Agent | 项目目录 |
| --- | --- |
| Codex | `.agents/skills/` |
| Claude Code | `.claude/skills/` |
| OpenCode | `.agents/skills/` |
| DeepSeek Harness | `.agents/skills/` |

在对话里可以说「用 plot-style 按我的风格绘制这张图」。样式数值见[配置文件](plot-style/assets/style.json)，原始样式依据见[样本观察](plot-style/references/origin-observations.md)。
