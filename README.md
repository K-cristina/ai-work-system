# AI Work System

一套把模糊想法逐步转化为可执行任务、可评审产出和可复用经验的工作系统。

## 目录结构

```
ai-work-system/
├── AGENTS.md
├── README.md
├── system/
│   ├── system-overview.md
│   ├── workflow-specification.md
│   ├── mode-registry.md
│   ├── modes/
│   │   ├── conversation.md
│   │   ├── research.md
│   │   ├── design.md
│   │   ├── delegation.md
│   │   ├── automation.md
│   │   └── orchestration.md
│   ├── workflow-registry.md
│   └── permission-policy.md
├── workflows/
│   ├── CON-001-idea-clarification.md
│   └── RES-001-user-problem-research.md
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
│   │   ├── CON-001/
│   │   └── RES-001/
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
2. 以 `system/workflow-specification.md` 为 Workflow 的唯一规范来源；用 `system/mode-registry.md` 选择工作方式，Formal 定义见 `system/modes/`。
3. 用 `.agents/skills/` 中的技能执行标准化工作；Skill 与 Workflow 不强制一对一。
4. 用 `templates/workflow-template.md` 创建 Workflow；已实现的正式定义放在 `workflows/`，注册表见 `system/workflow-registry.md`。
5. 在 `projects/` 中落地具体项目；Workflow 推荐路径需人工逐步批准，不自动执行。
6. 用 `evaluations/test-cases/` 中的用例验证 Workflow，用 `evaluations/reports/` 沉淀评估报告。
