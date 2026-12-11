# MODE-CON — Conversation

- **Canonical spec**: [Workflow Specification](../workflow-specification.md)
- **Registry**: [Mode Registry](../mode-registry.md)
- **Authority**: 流程、输出与交接以 [CON-001 Workflow 定义](../workflow-registry.md#1-con-001-idea-clarification) 为准；本页描述 MODE-CON 的工作方式，不重复定义 Workflow 字段。

## 1. Mode ID

`MODE-CON`

## 2. Name

Conversation（对话与澄清）

## 3. Purpose

把模糊想法、隐性假设和未对齐的目标转化为清晰、可确认的问题陈述。本模式产出的是**可讨论、可验证的问题边界**，不是需求或方案。

## 4. When to use

- 想法还很模糊，需要先聊清楚再判断做什么。
- 需要把 Known Facts、Observations、Assumptions、Desired Outcomes 分开，并单列 Unknowns。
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
- 区分 Known Facts / Observations / Assumptions / Desired Outcomes，单列 Unknowns，不把假设或观察写成事实。
- 识别并排序信息缺口，每轮选一个高价值问题；探索替代解释与反方论点。
- 生成结构化 Idea Brief 与待验证假设列表。
- 请求人工确认；未获确认时不进入下一 Workflow。
- 将每轮澄清和确认状态写入 Execution Log。

## 9. Standard execution process

1. 理解原始想法：逐字记录原始表述，确认理解一致。
2. 分离事实、观察、假设与目标：按 `Known Facts` / `Observations` / `Assumptions` / `Desired Outcomes` 四类归档，`Unknowns` 单列。
3. 识别最重要的信息缺口：对 Unknowns 排序，选出影响最大的缺口。
4. 每轮只问一个高价值问题：提出一个问题后停止，等待人工回答。
5. 根据回答更新问题理解：写入对应类别，更新缺口排序。
6. 探索替代解释与反方论点：至少两种解释与一个反方论点，交人工判断。
7. 综合生成 Idea Brief：按第 11 节全部必需章节生成草稿。
8. 取得人工确认：Human 确认或驳回；未确认时保持 `Review` / `Pending`，不交接。
9. 推荐下一步但不自动启动：写 `Recommended Next Step: RES-001`，仅建议；人工明确指示后才启动 RES-001。

本模式的实例流程以 [CON-001 §9](../../workflows/CON-001-idea-clarification.md) 为准。

## 10. Input requirements

| 输入 | 必需性 | 可用条件 |
| --- | --- | --- |
| 原始想法 / 用户诉求 | 必需 | 保留原话，可追溯来源 |
| 已知背景与约束 | 可选 | 有来源；缺失信息记为 Unknowns |
| 已有项目文档 | 可选 | 只读作为上下文，不改写 |
| 人工可回答问题 | 必需 | 每轮至少能回答一个关键问题 |

缺少必需输入时进入 `Blocked` 并记录缺失项，不生成最终 Idea Brief。

## 11. Expected outputs

- Idea Brief，主产物路径 `brief/idea-brief.md`（相对项目工作区根目录），含 11 个必需章节：Original Idea、Observations、Known Facts、Problem Hypotheses、Target Users、Usage Scenarios、Desired Outcomes、Assumptions、Unknowns、Risks、Recommended Next Step。
- 支持产物：待验证假设列表（来自 Assumptions）、带时间戳的人工确认记录（`Confirmed` / `Pending`）、逐轮问答与缺口排序记录、Execution Log。

完整定义见 [CON-001 §11](../../workflows/CON-001-idea-clarification.md)。

## 12. Constraints

- 每轮只提一个关键问题，不批量追问。
- 不臆造产品需求或技术方案。
- 不替人工做确认，不把 `Pending` 写成 `Confirmed`。
- 未获人工确认不得进入 RES-001；AI 不得自动执行下游 Workflow。
- 不把假设或观察写成 Known Facts；不直接跳到产品设计、MVP 范围或架构。
- 改动限制在 Idea Brief 与相关记录范围内，不修改产品范围或无关文件。
- 未执行的验证不得声称通过。

## 13. Completion criteria

- 原始想法被原样记录且可追溯。
- 四类信息齐全、Unknowns 单列；Idea Brief 含全部 11 个必需章节。
- 至少两种替代解释与一个反方论点被记录。
- 人工确认状态为 `Confirmed`，且有带时间戳的确认记录；下一步仅为建议，未自动启动 RES-001。
- 每条结论都可回溯到 Execution Log 中的某轮回答。
- `Completed` 只能由人工验收后写入；AI 自检不构成完成依据（见 [Evidence-Based Completion](../workflow-specification.md#8-evidence-based-completion-rules)）。

## 14. Escalation conditions

- 人工目标之间互相冲突，无法形成一句话问题陈述。
- 问题涉及预算、法务、隐私或超出项目授权范围。
- 关键必需信息多轮澄清后仍缺失。
- 升级时进入 `Escalated` 并提交问题、证据、候选选项与建议。

## 15. Handoff rules

- **标准交接（canonical handoff）**：`CON-001 → Human Approval → RES-001`。`Human Approval` 是强制关卡，不可跳过、不可由 AI 代替。
- `Confirmed` → 建议交接 [RES-001](../workflow-registry.md#2-res-001-user-problem-research)（`User Problem Research`）；携带 Idea Brief、Known Facts、Assumptions、Desired Outcomes、Unknowns、Risks 和确认记录。是否启动由人工明确指示，AI 不得自动执行。
- `Pending` / `Blocked` / `Review` → 停留在当前 Workflow，不产生下游任务，不做隐式交接。
- `Escalated` → 等待人工裁决；裁决后由人工决定是否交接。
- 交接产物标注状态为 `Final` 或 `Partial`，不得把未确认草稿标为 `Final`；取消或部分产物按 `Partial` 标注并保留，不删除证据。

## 16. Example workflows

| Workflow ID | Name | Definition | Skill |
| --- | --- | --- | --- |
| `CON-001` | Idea Clarification | [Workflow Registry](../workflow-registry.md#1-con-001-idea-clarification) | [idea-clarification](../../.agents/skills/idea-clarification/SKILL.md) |

一个 Mode 可包含多个 Workflow；本表只列出当前已定义的实例，不代表 `MODE-CON` 与 Workflow 一对一绑定。
