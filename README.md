# AI Work System

一套把模糊想法逐步转化为可执行任务、可评审产出和可复用经验的工作系统。

## 目录结构

```
ai-work-system/
├── AGENTS.md
├── README.md
├── system/
│   ├── system-overview.md
│   ├── mode-registry.md
│   ├── workflow-registry.md
│   └── permission-policy.md
├── .agents/
│   └── skills/
│       ├── idea-clarification/
│       │   ├── SKILL.md
│       │   ├── references/
│       │   └── assets/
│       ├── user-problem-research/
│       │   ├── SKILL.md
│       │   ├── references/
│       │   └── assets/
│       ├── mvp-definition/
│       │   ├── SKILL.md
│       │   ├── references/
│       │   └── assets/
│       ├── task-execution/
│       │   ├── SKILL.md
│       │   ├── references/
│       │   └── scripts/
│       ├── project-automation/
│       │   └── SKILL.md
│       └── project-orchestration/
│           └── SKILL.md
├── templates/
│   ├── workflow-template.md
│   ├── task-contract.md
│   ├── decision-record.md
│   └── evaluation-report.md
├── evaluations/
│   ├── test-cases/
│   └── reports/
└── projects/
    └── math-visual-learning/
        ├── brief/
        ├── research/
        ├── product/
        ├── technical/
        └── decisions/
```

## 使用方式

1. 先读 `AGENTS.md` 和 `system/` 下的系统文档。
2. 用 `.agents/skills/` 中的技能执行标准化工作。
3. 用 `templates/` 统一记录格式。
4. 在 `projects/` 中落地具体项目。
5. 用 `evaluations/` 沉淀测试用例与评估报告。
