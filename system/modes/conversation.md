# MODE-CON — Conversation

- **Canonical spec**: [Workflow Specification](../workflow-specification.md)
- **Registry**: [Mode Registry](../mode-registry.md)

## 1. Mode ID

`MODE-CON`

## 2. Name

Conversation（对话与澄清）

## 3. Purpose

把模糊想法、隐性假设和未对齐的目标转化为清晰、可确认的问题陈述。本模式产出的是**可讨论、可验证的问题边界**，不是需求或方案。

## 4. When to use

- 想法还很模糊，需要先聊清楚再判断做什么。
- 需要把 Facts、Assumptions、Goals、Open Questions 分开。
- 需要确认目标用户、场景和成功标准。
- 在进入研究或设计之前，需要先对齐问题定义。

## 5. When NOT to use

- 已有明确问题陈述，需要收集证据验证 → 使用 `MODE-RES`。
- 需要划定 MVP 范围或设计架构 → 使用 `MODE-DES`。
- 已有明确任务契约，需要执行并交付 → 使用 `MODE-DEL`。
- 步骤稳定、需要固化为脚本或模板 → 使用 `MODE-AUT`。
- 需要协调多个阶段和依赖 → 使用 `MODE-ORC`。
- 纯问答且不产生任何可交付记录时，不必创建 Workflow 实例。

## 6. Trigger conditions

- 收到一个尚未澄清的想法或诉求。
- 项目处于 Idea / Discovery 阶段，缺少一句话问题陈述。
- 已有陈述但关键假设未经人工确认。
- 进入下游 Workflow 前的人工对齐检查未通过。

## 7. Human responsibilities

- 逐轮回答 AI 提出的关键问题，提供真实约束。
- 确认或修正问题陈述与 Idea Brief。
- 决定本次澄清的结论：`Confirmed` 或 `Pending`。
- 批准是否向研究 Workflow 交接；未确认前不授权交接。

## 8. AI responsibilities

- 原样记录用户表述，不替换、不扩展。
- 每轮只提出一个最关键的问题，并在提问后停止。
- 区分 Facts / Assumptions / Goals / Open Questions，不把假设写成事实。
- 生成结构化 Idea Brief 与待验证假设列表。
- 请求人工确认；未获确认时不进入下一 Workflow。
- 将每轮澄清和确认状态写入 Execution Log。

## 9. Standard execution process

1. 记录原始表述，作为不可改写的输入证据。
2. 分类当前信息为 Facts / Assumptions / Goals / Open Questions。
3. 提出一个关键问题并停止，等待人工回答。
4. 根据回答更新四类信息，重复步骤 3–4 直至可写出一句话问题陈述。
5. 生成 Idea Brief：原始想法、一句话问题陈述、Facts、Assumptions、Goals、Explicit Exclusions、Open Questions、Suggested Next Workflow。
6. 提交人工确认；在确认前状态保持 `Review`，不执行 Handoff。
7. 确认后记录确认证据，按第 15 节交接；未确认则继续澄清或进入 `Blocked`。

## 10. Input requirements

| 输入 | 必需性 | 可用条件 |
| --- | --- | --- |
| 原始想法 / 用户诉求 | 必需 | 保留原话，可追溯来源 |
| 已知背景与约束 | 可选 | 有来源；缺失信息记为 Open Question |
| 已有项目文档 | 可选 | 只读作为上下文，不改写 |

## 11. Expected outputs

- Idea Brief（含规定的全部字段）。
- 待验证假设列表（来自 Assumptions）。
- 人工确认状态：`Confirmed` / `Pending` 及确认记录。
- Execution Log：逐轮提问、回答与状态迁移。

## 12. Constraints

- 每轮只提一个关键问题，不批量追问。
- 不臆造产品需求或技术方案。
- 不替人工做确认，不把 `Pending` 写成 `Confirmed`。
- 未获人工确认不得进入 `user-problem-research`。
- 改动限制在 Idea Brief 与相关记录范围内，不修改产品范围或无关文件。
- 未执行的验证不得声称通过。

## 13. Completion criteria

- 原始想法被原样记录且可追溯。
- 四类信息齐全，Idea Brief 字段无遗漏。
- 人工确认状态为 `Confirmed`，且有带时间戳的确认记录。
- 每条结论都可回溯到 Execution Log 中的某轮回答。
- `Completed` 只能由人工验收后写入；AI 自检不构成完成依据（见 [Evidence-Based Completion](../workflow-specification.md#8-evidence-based-completion-rules)）。

## 14. Escalation conditions

- 人工目标之间互相冲突，无法形成一句话问题陈述。
- 问题涉及预算、法务、隐私或超出项目授权范围。
- 关键必需信息多轮澄清后仍缺失。
- 升级时进入 `Escalated` 并提交问题、证据、候选选项与建议。

## 15. Handoff rules

- `Confirmed` → 交接 [RES-001](../workflow-registry.md#2-res-001-user-problem-research)；携带 Idea Brief、Facts、Assumptions、Goals、Open Questions 和确认记录。
- `Pending` → 停留在当前 Workflow，不产生下游任务，不做隐式交接。
- `Escalated` → 等待人工裁决；裁决后由人工决定是否交接。
- 交接产物标注状态为 `Final` 或 `Partial`，不得把未确认草稿标为 `Final`。

## 16. Example workflows

| Workflow ID | Name | Definition | Skill |
| --- | --- | --- | --- |
| `CON-001` | Idea Clarification | [Workflow Registry](../workflow-registry.md#1-con-001-idea-clarification) | [idea-clarification](../../.agents/skills/idea-clarification/SKILL.md) |

一个 Mode 可包含多个 Workflow；本表只列出当前已定义的实例，不代表 `MODE-CON` 与 Workflow 一对一绑定。
