# MODE-ORC — Orchestration

- **Canonical spec**: [Workflow Specification](../workflow-specification.md)
- **Registry**: [Mode Registry](../mode-registry.md)

## 1. Mode ID

`MODE-ORC`

## 2. Name

Orchestration（多步骤编排）

## 3. Purpose

协调多个 Mode、Workflow 与角色，按依赖关系推进整体目标，统一维护状态、检查点、风险与决策索引。

## 4. When to use

- 项目跨多个阶段，且阶段之间存在依赖或并行关系。
- 需要为每个阶段指定 Mode、负责人和验收条件。
- 需要统一汇总状态、阻塞项、风险和决策。
- 需要确保子 Workflow 的 Handoff 不丢失上下文。

## 5. When NOT to use

- 只有一个明确的执行步骤 → 使用 `MODE-DEL`。
- 只需要澄清问题 → 使用 `MODE-CON`。
- 只需要验证假设 → 使用 `MODE-RES`。
- 只需要产出方案 → 使用 `MODE-DES`。
- 只需要固化稳定流程 → 使用 `MODE-AUT`。
- 任务之间没有依赖，直接分别执行即可，无需编排层。
- 为了编排而引入工作流引擎、多智能体或外部平台。

## 6. Trigger conditions

- 项目目标已定义，阶段划分与任务依赖关系可见。
- 至少存在两个需要协调的 Workflow 或两个责任角色。
- 需要跨阶段检查点与统一状态汇总。
- 上游子流程出现阻塞，需要人工决策整体推进顺序。

## 7. Human responsibilities

- 定义项目目标、阶段划分和不可变约束。
- 批准推进计划、检查点和跨阶段优先级。
- 裁决跨阶段资源冲突与超权限决策。
- 验收整体结果，确认所有子流程的最终状态。

## 8. AI responsibilities

- 拆解阶段与依赖，建议每个阶段使用的 Mode 和 Workflow ID。
- 维护状态汇总、风险与阻塞项清单、决策索引。
- 在子流程就绪时提醒人工启动，不隐式启动下游流程。
- 汇总 Handoff 产物，检查上下文完整性。
- 如实报告不一致状态与未完成项；不代替人工做跨阶段决策。

## 9. Standard execution process

1. 收集项目目标、阶段划分、任务依赖与已有 Workflow 状态。
2. 为每个阶段映射 Mode、Workflow ID、负责人和验收条件。
3. 定义检查点、Handoff 条件与人工审批边界。
4. 按依赖推进子 Workflow；每次启动 / 结束都记录状态与证据。
5. 汇总风险、阻塞项、决策和偏差，提交人工检查点评审。
6. 根据人工裁决调整计划；裁决与修订写入决策记录。
7. 所有子流程完成后提交整体结果供人工验收；AI 不自行宣布整体完成。

## 10. Input requirements

| 输入 | 必需性 | 可用条件 |
| --- | --- | --- |
| 项目目标与阶段划分 | 必需 | 有人工确认来源 |
| 任务依赖清单 | 必需 | 可判断先后与阻塞关系 |
| 子 Workflow 状态 | 可选 | 缺失时标记为 `Not Started` |
| 检查点与决策记录 | 可选 | 只读取，不覆盖已有决策 |

## 11. Expected outputs

- 项目推进计划：阶段、Mode、Workflow ID、负责人、验收条件。
- 状态汇总：每个子 Workflow 的 State 与最近证据引用。
- 风险与阻塞项清单：责任人、解除条件、升级状态。
- 决策索引：指向具体决策记录的链接。
- Execution Log：启动、检查点、状态迁移与人工裁决记录。

## 12. Constraints

- 不引入工作流引擎、多智能体基础设施或外部编排平台；v0.1 保持一人一主 AI 可执行。
- 不隐式启动下游 Workflow；启动必须满足其 Trigger 和人工审批条件。
- 不修改上游已批准决策，不覆盖子流程产出的证据。
- 不把状态汇总当作验收证据；状态与验收分离。
- 不替人工决定优先级、资源分配或对外动作。
- 不创建与现有 Workflow 重复的流程定义。

## 13. Completion criteria

- 所有子 Workflow 处于 `Completed` 或经人工确认的 `Cancelled`。
- 状态汇总与每个子 Workflow 的 `State` 字段一致。
- 风险、阻塞项与决策索引完整，未解决项已明确标注。
- 人工对整体结果逐项验收并留下记录；`Completed` 仅由人工写入（见 [Evidence-Based Completion](../workflow-specification.md#8-evidence-based-completion-rules)）。

## 14. Escalation conditions

- 子 Workflow 长期 `Blocked`，影响关键路径。
- 阶段间依赖冲突，或并行任务争夺同一权限 / 资源。
- 需要跨阶段变更范围、预算或已批准决策。
- 子流程 Handoff 产物缺失或状态不一致且无法自行核对。
- 升级时进入 `Escalated`，附状态汇总、依赖图、阻塞证据与候选方案。

## 15. Handoff rules

- 子流程 → 按各自 Handoff 规则执行；编排层只核对产物与状态，不替子流程验收。
- 整体完成 → `End`，归档推进计划、状态汇总、风险清单和决策索引。
- 部分取消 → 仅归档已人工确认的部分产物，其余标为 `Partial`。
- 编排层不得把 `Review` 状态的子流程写成 `Completed`；发现不一致则记录并请求人工核对。

## 16. Example workflows

| Workflow ID | Name | Definition | Skill |
| --- | --- | --- | --- |
| `ORC-001` | Project Orchestration | [Workflow Registry](../workflow-registry.md#8-orc-001-project-orchestration) | [project-orchestration](../../.agents/skills/project-orchestration/SKILL.md) |

一个 Mode 可包含多个 Workflow；本表只列出当前已定义的实例，不代表一对一绑定。
