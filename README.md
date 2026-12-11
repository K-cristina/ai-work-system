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
2. 以 `system/workflow-specification.md` 为 Workflow 的唯一规范来源；用 `system/mode-registry.md` 选择工作方式，Formal 定义见 `system/modes/`。
3. 用 `.agents/skills/` 中的技能执行标准化工作；Skill 与 Workflow 不强制一对一。
4. 用 `templates/workflow-template.md` 创建 Workflow，其他模板统一记录格式。
5. 在 `projects/` 中落地具体项目。
6. 用 `evaluations/` 沉淀测试用例与评估报告。
