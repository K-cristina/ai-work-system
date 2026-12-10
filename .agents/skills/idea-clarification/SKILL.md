---
name: idea-clarification
description: This skill should be used when a project is in the Idea / Discovery stage and a vague idea needs to be converted into a verifiable problem statement and Idea Brief through one-question-at-a-time clarification.
agent_created: true
---

# CON-001 Idea Clarification Workflow

## Objective

Convert a vague idea into a clear, verifiable problem statement and an Idea Brief.

- **Workflow ID**: CON-001
- **Stage**: Idea / Discovery
- **Goal**: 让模糊想法变得可讨论、可验证，而不是提前产生需求或方案。

## Trigger

- 收到一个尚未澄清的想法或诉求。
- 项目处于 Idea / Discovery 阶段，缺少明确的问题陈述。
- 在进入 `user-problem-research` 之前，需要先确认问题边界。

## Input

- 原始想法或用户诉求：保留原始表述，不提前改写。
- 已知背景与约束：已有信息，不补造缺失信息。
- 已有项目文档：如有，仅作为上下文读取。

## Execution Process

1. **记录原始表述**：原样记录用户给出的想法，不替换、不扩展。
2. **分类信息**：把当前信息分成四类：
   - `Facts`：有明确来源或已被确认的信息。
   - `Assumptions`：尚未验证但被默认成立的信息。
   - `Goals`：希望达成的目标。
   - `Open Questions`：尚未回答的问题。
3. **提出一个关键问题**：每轮只提出一个最关键的问题，优先针对缺失的 Facts 或影响最大的 Assumption。
4. **等待人工回答**：提出一个问题后停止，不自行补全答案。
5. **迭代澄清**：根据回答更新四类信息，重复步骤 3–4，直到可以写出一句话问题陈述。
6. **生成 Idea Brief**：按下方结构输出草稿。
7. **请求人工确认**：明确询问人工是否确认 Idea Brief；在得到确认前停止，不进入下一工作流。

### Idea Brief 结构

- **原始想法**：原样记录。
- **一句话问题陈述**： `<目标对象> 在 <场景> 下遇到 <问题>，希望通过 <方向> 改善。`
- **Facts**：已确认的信息。
- **Assumptions**：待验证的假设。
- **Goals**：本次澄清确认的目标。
- **Explicit Exclusions**：明确不作为本次范围的内容，非臆造需求。
- **Open Questions**：仍需研究的问题。
- **Suggested Next Workflow**：建议名称，仅建议，不执行。

## Constraints

- 每次只提出一个关键问题。
- 区分事实、假设与目标；不得把假设写成事实。
- 不臆造产品需求或技术方案。
- 不替人工做确认；未经人工确认不得进入下一工作流。
- 保持改动在 Idea Brief 范围内，不修改无关文件。
- 未执行的验证不得声称通过。

## Output

- **Idea Brief**：按上述结构生成。
- **待验证假设列表**：来自 `Assumptions`。
- **人工确认状态**：`Confirmed` 或 `Pending`。

## Acceptance Criteria

- [ ] 原始想法被原样记录。
- [ ] 信息被分为 `Facts`、`Assumptions`、`Goals`、`Open Questions`。
- [ ] 每轮只提出一个关键问题。
- [ ] Idea Brief 包含规定的全部字段。
- [ ] 未出现自造需求或技术方案。
- [ ] 人工确认状态被明确标注。
- [ ] 状态为 `Pending` 时，未进入下一工作流。

## Handoff

- **人工确认后**：把 Idea Brief 交给 `user-problem-research` 工作流，并携带 `Facts`、`Assumptions`、`Goals`、`Open Questions`。
- **人工未确认**：停留在本工作流，继续按单问题澄清，不执行 Handoff。
- **交接产物**：Idea Brief、待验证假设列表、人工确认记录。
