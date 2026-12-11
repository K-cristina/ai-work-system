# System Overview

## Core Principles

1. **先澄清，再执行**：问题没定义清楚前不进入实现。
2. **任务有契约**：每项任务都应有明确的输入、输出和验收标准。
3. **决策留痕**：关键选择写入决策记录，便于追溯。
4. **结果可评估**：产出需要被检查、评分和复盘。

## Main Flow

```
idea-clarification
  → user-problem-research
  → mvp-definition
  → architecture-design
  → task-execution
  → quality-review
```

## Work Modes

Mode 是工作方式，不是流程。正式定义见 [Mode Registry](mode-registry.md) 与 `system/modes/`；Workflow 字段和状态规则见 [Workflow Specification](workflow-specification.md)。

| Mode ID | Name | Purpose | Definition |
| --- | --- | --- | --- |
| `MODE-CON` | Conversation | 对话与澄清 | [modes/conversation.md](modes/conversation.md) |
| `MODE-RES` | Research | 调研与验证 | [modes/research.md](modes/research.md) |
| `MODE-DES` | Design | 方案设计 | [modes/design.md](modes/design.md) |
| `MODE-DEL` | Delegation | 任务委派与执行 | [modes/delegation.md](modes/delegation.md) |
| `MODE-AUT` | Automation | 流程自动化 | [modes/automation.md](modes/automation.md) |
| `MODE-ORC` | Orchestration | 多步骤编排 | [modes/orchestration.md](modes/orchestration.md) |

## Skill Mapping

| Skill | Mode | Example Workflow ID |
| --- | --- | --- |
| `idea-clarification` | `MODE-CON` | `CON-001` |
| `user-problem-research` | `MODE-RES` | `RES-001` |
| `mvp-definition` | `MODE-DES` | `DES-001` |
| `task-execution` | `MODE-DEL` | `DEL-001` |
| `project-automation` | `MODE-AUT` | `AUT-001` |
| `project-orchestration` | `MODE-ORC` | `ORC-001` |

此表仅记录当前示例，不构成一对一约束：一个 Workflow 可由多个 Skill 实现，一个 Skill 可服务多个 Workflow。尚未定义 Skill 的 Workflow：`DES-002` architecture-design、`DEL-002` quality-review（v0.1 可手工执行）。
