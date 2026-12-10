# ppt-workflow：问答驱动的 PPT 七步工作流技能

一个 Claude Code / Claude 技能（Skill）。每次让 AI 做 PPT 时，它先在对话里一问一答，弄清楚你的场景、受众、风格和内容，然后按七步方法论出方案、做 PPT，并且会按题材（学术汇报、工作汇报、答辩竞选、教学课件、商务路演、文化宣传、活动或儿童向）调整流程。

```
定位使用场景 → 确定设计风格 → 梳理表达内容 → 搭建画面版心 → 匹配表达架构 → 排版精致美化 → 设计动画效果
```

## 目录

```
ppt-workflow/
├── SKILL.md                      # 主流程：七步，每步要问什么、产出什么
└── references/
    ├── question-bank.md          # 分步问答题库（带选项和推荐项）
    ├── topic-playbooks.md        # 七类题材的流程调整与默认值
    ├── design-rules.md           # 版心、五个排版原理、字体/颜色/图片三原则（含数值）
    ├── layout-patterns.md        # 内容关系 → 版式对照表
    ├── software-techniques.md    # WPS / PowerPoint 操作技巧（文字、图片、形状、布尔运算、平滑切换、动画）
    ├── resources.md              # 素材、字体、配色、灵感网站
    └── checklist.md              # 交付前逐页自查清单
```

## 安装

把 `ppt-workflow` 文件夹复制到 `~/.claude/skills/`：

```powershell
git clone https://github.com/Evonzhou/ppt-workflow-skill.git
Copy-Item -Recurse ppt-workflow-skill\ppt-workflow $HOME\.claude\skills\
```

然后在对话里说“帮我做个 PPT”，或者输入 `/ppt-workflow`。

## 来源

方法论整理自 B 站教程视频《一套完整的制作 PPT 方法论》（驰影后期传媒）的学习笔记，并补充了通用版式规则和按题材调整的流程。
