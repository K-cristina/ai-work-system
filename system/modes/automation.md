# MODE-AUT — Automation

- **Canonical spec**: [Workflow Specification](../workflow-specification.md)
- **Registry**: [Mode Registry](../mode-registry.md)

## 1. Mode ID

`MODE-AUT`

## 2. Name

Automation（流程自动化）

## 3. Purpose

把重复、稳定、规则明确的工作固化为可复用的技能、模板或脚本，并保留试运行与失败记录，使同类执行结果一致。

## 4. When to use

- 同类任务已重复执行，步骤和判定标准稳定。
- 人工执行容易遗漏或出现不一致。
- 已有可复用的脚本、模板或检查清单可作为基础。
- 需要在 v0.1 范围内固化工作，而不引入外部编排平台。

## 5. When NOT to use

- 任务只做一次或步骤仍在变化 → 使用 `MODE-DEL`。
- 需要人工判断的审批决策 → 保留在人工边界内，不自动化。
- 流程尚未验证或证据不足 → 使用 `MODE-RES` / `MODE-DEL`。
- 目标是协调多阶段依赖 → 使用 `MODE-ORC`。
- 需要覆盖已有技能、决策记录或产品范围 → 先取得人工授权。
- 自动化会绕过权限策略或隐藏失败记录。

## 6. Trigger conditions

- 同一类任务至少重复出现两次且步骤稳定。
- 人工重复劳动导致明显不一致或遗漏。
- 已有明确的输入、规则、输出边界可供抽象。
- 人工提出固化请求并给出允许修改的范围。

## 7. Human responsibilities

- 确认候选流程确实稳定、值得固化。
- 定义规则、边界和允许自动化的权限范围。
- 批准新增或修改的技能、模板、脚本。
- 审阅试运行结果与失败记录，决定是否纳入使用。

## 8. AI responsibilities

- 汇总历史执行记录，识别稳定重复环节。
- 抽象输入、规则、输出和失败处理方式。
- 编写技能 / 模板 / 脚本草案与使用说明。
- 在授权范围内试运行，如实记录偏差与失败。
- 不自动扩大权限，不删除失败记录，不自行把草案登记为正式技能。

## 9. Standard execution process

1. 收集同类任务的历史执行记录与失败记录。
2. 识别稳定环节，标出仍需人工判断的步骤。
3. 抽象输入、规则、输出边界和异常分支。
4. 编写或更新技能、模板、脚本草案与使用说明。
5. 在安全范围内试运行，记录输入、输出、耗时与偏差。
6. 提交人工评审；批准后纳入使用，未批准则 `Rejected` 返工或 `Cancelled`。
7. 后续执行中持续记录失败案例，按版本规则修订。

## 10. Input requirements

| 输入 | 必需性 | 可用条件 |
| --- | --- | --- |
| 历史执行记录 | 必需 | 至少两次同类执行，可追溯 |
| 规则与边界 | 必需 | 明确哪些判断不得自动化 |
| 现有技能 / 模板 / 脚本 | 可选 | 只读参考，覆盖需授权 |
| 试运行环境与权限 | 可选 | 默认遵循 [Permission Policy](../permission-policy.md) |

## 11. Expected outputs

- 自动化技能 / 模板 / 脚本草案及其路径。
- 使用说明：输入、调用方式、预期输出、失败处理。
- 试运行记录：输入、输出、偏差与结论。
- 失败记录：未覆盖场景与已知限制。
- Execution Log：设计、试运行与人工批准记录。

## 12. Constraints

- 不自动化未验证的流程，不固化人工审批决策。
- 不引入工作流引擎、多智能体基础设施或外部编排平台。
- 不删除或美化失败记录；失败是修订依据。
- 未经批准不覆盖已有技能、决策记录或产品范围。
- 不为追求复用而创建重复技能；优先扩展已有能力包。
- 未实际试运行的产物不得声称可用。

## 13. Completion criteria

- 抽象后的输入、规则、输出边界与历史执行一致。
- 试运行结果与预期一致，偏差与失败已记录。
- 使用说明完整，另一名执行者可按说明运行。
- 人工批准纳入使用并留下记录；`Completed` 仅由人工写入（见 [Evidence-Based Completion](../workflow-specification.md#8-evidence-based-completion-rules)）。

## 14. Escalation conditions

- 规则之间冲突，或历史执行记录互相矛盾。
- 固化需要超出当前授权的权限或访问外部平台。
- 试运行造成与预期不符的副作用。
- 修订会影响已批准技能或决策记录。
- 升级时进入 `Escalated`，附历史记录、草案、试运行结果与影响范围。

## 15. Handoff rules

- 批准后 → 由人工决定是否纳入 `.agents/skills/`；可交接 [ORC-001](../workflow-registry.md#8-orc-001-project-orchestration) 用于跨项目推广。
- 携带草案产物、使用说明、试运行记录、失败记录与批准记录。
- 未批准 → 停留在 `Rejected` 或按人工指示取消；不得作为正式 skill 引用。
- 后续版本修订必须按 [Workflow Specification](../workflow-specification.md#32-版本) 记录版本变化。

## 16. Example workflows

| Workflow ID | Name | Definition | Skill |
| --- | --- | --- | --- |
| `AUT-001` | Project Automation | [Workflow Registry](../workflow-registry.md#7-aut-001-project-automation) | [project-automation](../../.agents/skills/project-automation/SKILL.md) |

一个 Mode 可包含多个 Workflow；Workflow 也可由零个或多个 Skill 实现，不作一对一要求。
