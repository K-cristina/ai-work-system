# MODE-DEL — Delegation

- **Canonical spec**: [Workflow Specification](../workflow-specification.md)
- **Registry**: [Mode Registry](../mode-registry.md)

## 1. Mode ID

`MODE-DEL`

## 2. Name

Delegation（任务委派与执行）

## 3. Purpose

把已批准的目标拆解为边界清晰、可独立验收的任务契约，按契约执行，并以证据完成交付与验收。

## 4. When to use

- 已有明确的方案、任务目标或任务契约。
- 需要把工作交给人、AI 或工具，并写清责任与验收标准。
- 需要逐项检查产出是否满足契约。
- 需要记录执行过程中的问题、失败与返工。

## 5. When NOT to use

- 目标尚未澄清 → 使用 `MODE-CON`。
- 假设尚未验证 → 使用 `MODE-RES`。
- 需要产生新方案或范围决策 → 使用 `MODE-DES`。
- 步骤已经稳定，需要固化而不是执行一次 → 使用 `MODE-AUT`。
- 重点是跨阶段依赖与整体状态跟踪 → 使用 `MODE-ORC`。
- 没有验收标准或负责人时，不创建委派 Workflow。

## 6. Trigger conditions

- 上游设计 Workflow 已批准并交接。
- 已有 [Task Contract](../../templates/task-contract.md) 或等价的明确任务定义。
- 需要按既定契约返工或补充证据。

## 7. Human responsibilities

- 定义或确认任务目标、输入、输出、权限级别和验收标准。
- 指定负责人，批准涉及外部或破坏性动作的授权。
- 逐条验收产出；决定接受、驳回、返工或取消。
- 对质量评估结论负责，尤其是对外发布与合并决策。

## 8. AI responsibilities

- 复核契约，发现矛盾或缺项时停止并请求澄清。
- 拆解步骤、识别依赖并给出执行计划。
- 在授权范围内执行任务，持续自检并保留证据。
- 提交产出、执行日志和问题记录；失败时如实报告。
- 不自行宣布验收通过，不越过权限执行外部动作。

## 9. Standard execution process

1. 复核任务契约：目标、输入、输出、验收标准、依赖、权限级别。
2. 拆解执行步骤并识别依赖；发现契约缺项则进入 `Blocked`。
3. 按步骤执行，记录命令、结果与证据路径。
4. 运行可用的检查或测试，只记录实际执行过的结果。
5. 提交产出、问题记录与 Execution Log，状态进入 `Review`。
6. 由人工按 [DEL-002](../workflow-registry.md#6-del-002-quality-review) 或同等检查方式验收。
7. 接受则 `Completed`；驳回则 `Rejected`，经人工授权后返工；必要时 `Escalated`。

## 10. Input requirements

| 输入 | 必需性 | 可用条件 |
| --- | --- | --- |
| 任务契约 | 必需 | 含目标、输入、输出、验收标准、权限 |
| 相关设计与上下文 | 必需 | 来自已批准方案或明确任务背景 |
| 依赖产物 | 可选 | 未就绪时进入 `Blocked` |
| 权限与工具清单 | 可选 | 默认遵循 [Permission Policy](../permission-policy.md) |

## 11. Expected outputs

- 符合验收标准的产出及其存放路径。
- 执行日志：步骤、命令 / 动作、结果、证据引用。
- 问题与失败记录：含未解决项和已尝试的修复。
- 质量评估记录（如执行 DEL-002）：逐条标准与证据。

## 12. Constraints

- 无契约不执行；契约变更必须经人工确认并留痕。
- 不修改任务范围外的文件，不覆盖已有决策记录。
- 未实际运行的测试不得声称通过；失败证据不得删除。
- 不自行验收、不自行批准合并、发布或对外发送。
- 不替人工指定新的负责人或权限。
- 与 [Permission Policy](../permission-policy.md) 冲突时以策略为准并升级。

## 13. Completion criteria

- 任务契约中每条验收标准都有对应证据。
- 产出路径明确，且与 Execution Log 的提交记录一致。
- 失败与未解决项已如实列出，不隐藏。
- 人工逐条验收并留下记录；`Completed` 仅由人工写入（见 [Evidence-Based Completion](../workflow-specification.md#8-evidence-based-completion-rules)）。

## 14. Escalation conditions

- 任务契约内部矛盾，或与已批准决策冲突。
- 关键依赖长期不可用，重试后仍阻塞。
- 需要超出当前授权的外部动作或破坏性操作。
- 同一问题多次返工仍未达到验收标准。
- 升级时进入 `Escalated`，附契约、失败记录与候选处理方案。

## 15. Handoff rules

- 验收通过 → 交接 [ORC-001](../workflow-registry.md#8-orc-001-project-orchestration) 或 `End`，携带产出、验收记录与证据。
- 人工驳回 → 状态 `Rejected`；仅在人工授权返工后回到 `In Progress`。
- 取消 → 保留部分产物并标为 `Partial`，记录原因，不删除已有证据。
- 不得把 `Review` 状态的自检结果作为下游 Workflow 的已完成输入。

## 16. Example workflows

| Workflow ID | Name | Definition | Skill |
| --- | --- | --- | --- |
| `DEL-001` | Task Execution | [Workflow Registry](../workflow-registry.md#5-del-001-task-execution) | [task-execution](../../.agents/skills/task-execution/SKILL.md) |
| `DEL-002` | Quality Review | [Workflow Registry](../workflow-registry.md#6-del-002-quality-review) | —（v0.1 尚未定义 Skill） |

一个 Mode 可包含多个 Workflow；Skill 不是 Workflow 的必需一对一实现。
