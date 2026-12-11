# MODE-DES — Design

- **Canonical spec**: [Workflow Specification](../workflow-specification.md)
- **Registry**: [Mode Registry](../mode-registry.md)

## 1. Mode ID

`MODE-DES`

## 2. Name

Design（方案设计）

## 3. Purpose

把已验证的问题与约束转化为可执行方案：划定范围、比较候选路径、记录关键决策，并给出可验收的标准草案。

## 4. When to use

- 用户问题已有研究结论和证据支撑。
- 需求已明确，但实现路径不清晰。
- 需要设计 MVP 范围、产品结构、系统架构或交互流程。
- 需要识别关键决策点并留下可追溯的决策记录。

## 5. When NOT to use

- 问题或假设尚未验证 → 使用 `MODE-RES`。
- 只需要澄清目标与边界 → 使用 `MODE-CON`。
- 方案已批准，需要按契约执行 → 使用 `MODE-DEL`。
- 流程已稳定，需要固化为模板或脚本 → 使用 `MODE-AUT`。
- 需要跟踪跨阶段依赖与状态 → 使用 `MODE-ORC`。
- 只为“看起来完整”而补方案，没有实际决策需求。

## 6. Trigger conditions

- 上游研究结论已由人工接受并交接。
- 出现明确的方案设计请求，且输入包含目标、约束与证据。
- 已批准方案需要修订，且修订范围经人工确认。

## 7. Human responsibilities

- 确认需求、证据边界和不可变约束。
- 在候选方案中做出选择，批准范围与长期技术选型。
- 确认决策记录与验收标准草案。
- 决定是否把方案转为任务契约或交由编排 Workflow 推进。

## 8. AI responsibilities

- 回顾研究结论、用户目标与约束，识别决策点。
- 提出多个候选方案，明确各自前提与适用条件。
- 评估复杂度、风险、可维护性与对范围的影响。
- 给出推荐但不做批准；用决策记录草案呈现取舍理由。
- 标出未决问题与需要人工决策的事项。
- 把方案、评估和决策过程写入 Execution Log。

## 9. Standard execution process

1. 回顾输入：研究结论、证据、用户目标、技术与资源约束。
2. 明确本次设计要解决的问题与不解决的问题。
3. 提出至少两个候选方案（若只有一个，说明原因与替代路径）。
4. 按统一维度评估候选：复杂度、风险、可维护性、范围影响、可逆性。
5. 给出推荐方案与理由，标出需要人工决策的点。
6. 用 [Decision Record](../../templates/decision-record.md) 记录候选、选择与影响，提交人工批准。
7. 批准后形成可交付的方案文档与验收标准草案；未批准则保持 `Review` 或进入 `Rejected` 返工。

## 10. Input requirements

| 输入 | 必需性 | 可用条件 |
| --- | --- | --- |
| 研究结论与证据摘要 | 必需 | 来自已接受的 `MODE-RES` 产物 |
| 用户目标与范围约束 | 必需 | 有人工确认来源 |
| 技术 / 质量 / 资源约束 | 可选 | 缺失项标记为假设 |
| 已有决策记录 | 可选 | 只读取，不覆盖 |

## 11. Expected outputs

- 方案文档：模块 / 范围结构、关键流程、边界说明。
- 范围清单：做什么与明确不做什么。
- 决策记录：候选方案、选择、理由、影响与风险。
- 验收标准草案：可观察、可测试。
- 风险与未决问题清单。
- Execution Log：评估过程与人工批准记录。

## 12. Constraints

- 不臆造产品需求或技术方案；证据不足时写“待验证”。
- 不把 AI 推荐写成已批准决策。
- 未经人工批准不进入实现 Workflow，不修改产品范围或已有决策记录。
- 不改变 Math Visual Learning 等产品范围，除非有明确人工授权。
- 不创建多个等价方案文档造成重复定义；以单一决策记录为准。
- 未执行的验证不得声称通过。

## 13. Completion criteria

- 每个决策点都有候选、评估与明确选择。
- 范围清单包含排除项，且与 Objective 一致。
- 决策记录已获人工批准，批准可追溯到记录。
- 验收标准草案可逐条检查。
- `Completed` 仅由人工验收写入（见 [Evidence-Based Completion](../workflow-specification.md#8-evidence-based-completion-rules)）。

## 14. Escalation conditions

- 候选方案在成本、风险或范围上冲突且人工未授权决策。
- 需要预算、法务、隐私或外部平台相关的选型判断。
- 证据不足以支撑任何候选方案。
- 升级时进入 `Escalated`，附方案对比、决策记录草案与建议。

## 15. Handoff rules

- 批准后 → [DEL-001](../workflow-registry.md#5-del-001-task-execution) 生成任务契约并执行；复杂项目可先交 [ORC-001](../workflow-registry.md#8-orc-001-project-orchestration)。
- 携带方案文档、范围清单、决策记录、验收标准草案与风险清单。
- 未批准 → 不交接执行任务，不进入 `In Progress` 的实现步骤。
- 修订已批准方案必须先取得人工授权，旧决策记录标记 `Superseded by`。

## 16. Example workflows

| Workflow ID | Name | Definition | Skill |
| --- | --- | --- | --- |
| `DES-001` | MVP Definition | [Workflow Registry](../workflow-registry.md#3-des-001-mvp-definition) | [mvp-definition](../../.agents/skills/mvp-definition/SKILL.md) |
| `DES-002` | Architecture Design | [Workflow Registry](../workflow-registry.md#4-des-002-architecture-design) | —（v0.1 尚未定义 Skill） |

一个 Mode 可包含多个 Workflow；Workflow 也可由零个或多个 Skill 实现，不作一对一要求。
