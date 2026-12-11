# MODE-RES — Research

- **Canonical spec**: [Workflow Specification](../workflow-specification.md)
- **Registry**: [Mode Registry](../mode-registry.md)

## 1. Mode ID

`MODE-RES`

## 2. Name

Research（调研与验证）

## 3. Purpose

围绕已定义的问题收集可追溯证据，验证关键假设，区分事实、观点与推测，并输出结构化结论与待验证问题。

## 4. When to use

- 已有一句话问题陈述和待验证假设列表。
- 需要判断用户问题是否真实存在、是否值得继续。
- 需要了解目标用户、使用场景和现有替代方案。
- 需要在多个选项之间做有证据支撑的取舍。

## 5. When NOT to use

- 问题尚未澄清 → 使用 `MODE-CON`。
- 证据已足够，需要划定范围或做方案决策 → 使用 `MODE-DES`。
- 需要按契约执行具体工作 → 使用 `MODE-DEL`。
- 已稳定的重复检查需要固化 → 使用 `MODE-AUT`。
- 需要协调多个阶段的依赖和进度 → 使用 `MODE-ORC`。
- 只需给出个人意见且无需证据时，不应创建研究 Workflow。

## 6. Trigger conditions

- 上游 `CON-001` 已获人工确认并交接。
- 出现明确的研究问题、信息来源边界和验证目标。
- 已有结论与新证据冲突，需要复核。

## 7. Human responsibilities

- 确认研究问题、来源边界和允许使用的资料。
- 提供访谈、数据或内部资料访问授权。
- 判断证据可信度与结论是否可接受。
- 决定是否将研究结论交给设计 Workflow。

## 8. AI responsibilities

- 制定研究计划，明确问题、来源和记录方式。
- 收集证据并逐条标注来源与获取时间。
- 区分 Facts、Opinions、Inferences 与 Open Questions。
- 对比现有方案与替代方式，说明取舍理由。
- 输出结构化结论，明确保留的不确定性。
- 把来源、证据与判断写入 Execution Log。

## 9. Standard execution process

1. 复核问题陈述与待验证假设，定义研究问题和信息来源。
2. 在授权范围内收集证据，记录来源、时间和原文引用。
3. 将证据分类为 Facts / Opinions / Inferences，并标记不确定性。
4. 调研目标用户与场景，分析现有方案和替代方式。
5. 逐条对照假设给出结论：支持 / 反驳 / 证据不足。
6. 提交结论、证据摘要和待验证问题，等待人工评审。
7. 根据评审结果结束、返工或升级；AI 不得自行标记完成。

## 10. Input requirements

| 输入 | 必需性 | 可用条件 |
| --- | --- | --- |
| 一句话问题陈述 | 必需 | 来自已确认的 Idea Brief |
| 待验证假设列表 | 必需 | 每项假设可被证据检验 |
| 来源边界与访问授权 | 可选 | 未授权来源不得使用 |
| 目标用户与场景假设 | 可选 | 标注为假设而非事实 |

## 11. Expected outputs

- 调研结论：逐条对应假设，含支持 / 反驳 / 证据不足。
- 证据摘要：来源、时间、引用、可信度说明。
- 待验证问题清单与保留的不确定性。
- 方案对比表及取舍理由（如适用）。
- Execution Log：研究计划、证据记录与状态迁移。

## 12. Constraints

- 不编造来源、引用或数据；无证据时明确写“证据不足”。
- 不把观点或推测写成事实。
- 不访问未授权资料，不收集隐私数据用于非授权目的。
- 不替人工做取舍决策；建议与决策分离。
- 不基于未验证结论修改产品范围或技术方案。
- 未执行的检索或访谈不得声称已完成。

## 13. Completion criteria

- 每条假设都有明确结论和至少一处可复核证据。
- 证据已区分 Facts / Opinions / Inferences，并标注来源时间。
- 不确定性未被隐藏，待验证问题已列出。
- 人工逐条验收并留下评审记录；`Completed` 仅由人工写入（见 [Evidence-Based Completion](../workflow-specification.md#8-evidence-based-completion-rules)）。

## 14. Escalation conditions

- 关键证据相互冲突且无法通过补充检索解决。
- 需要外部访谈、付费数据或隐私数据的授权。
- 研究结论与已批准决策冲突。
- 升级时进入 `Escalated`，附研究计划、证据冲突点和候选判断。

## 15. Handoff rules

- 人工接受后 → 交接 [DES-001](../workflow-registry.md#3-des-001-mvp-definition) 或 [DES-002](../workflow-registry.md#4-des-002-architecture-design)；携带结论、证据摘要、待验证问题。
- 证据不足 → 返回本 Workflow 补充研究，需人工授权返工。
- 人工驳回 → 状态 `Rejected`，按驳回记录修订后再提交。
- 不把“证据不足”的结论当作已验证事实交接。

## 16. Example workflows

| Workflow ID | Name | Definition | Skill |
| --- | --- | --- | --- |
| `RES-001` | User Problem Research | [Workflow Registry](../workflow-registry.md#2-res-001-user-problem-research) | [user-problem-research](../../.agents/skills/user-problem-research/SKILL.md) |

一个 Mode 可包含多个 Workflow；本表只列出当前已定义的实例。
