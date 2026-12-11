---
name: idea-clarification
description: This skill implements CON-001 (Idea Clarification). Use it when a project is in the Idea / Discovery stage and a vague idea must be converted into a structured, human-reviewable Idea Brief through one-question-at-a-time clarification. It does not produce requirements or solutions and does not start downstream work automatically.
agent_created: true
---

# CON-001 — Idea Clarification (Skill)

- **Workflow ID**: `CON-001`
- **Name**: Idea Clarification
- **Mode**: `MODE-CON`
- **Implements**: [CON-001 Workflow definition](../../../workflows/CON-001-idea-clarification.md)
- **Canonical rules**: [Workflow Specification v0.1](../../../system/workflow-specification.md)
- **Mode definition**: [MODE-CON](../../../system/modes/conversation.md)
- **Registry**: [Workflow Registry](../../../system/workflow-registry.md)
- **Authority**: 本 Skill 实现 CON-001。全局规则以 Canonical spec 为准，预期行为以 CON-001 Workflow 定义为准；若二者冲突，以 Workflow 定义为准。
- **Version**: 不设 Skill 版本号（按 git 规则，由提交历史记录变更；规范未定义 Skill 版本字段）。

## Objective

把一个不完整、未结构化的想法转化为结构化、可人工评审的 Idea Brief，并明确尚未回答的问题。

## Trigger

- 收到尚未澄清的想法或用户诉求，原始表述可逐字记录。
- 项目处于 Idea / Discovery 阶段，尚无可验证的问题陈述或 Idea Brief。
- 进入 RES-001 前需要先由人工确认问题边界。
- 前置状态必须为 `Not Started` 或 `Ready`；不得在已有批准方案时重启本流程。

缺少可逐字记录的原始想法或缺少人工可回答的问题时，不生成最终 Brief，状态进入 `Blocked` 并记录缺失项与解除条件。

## Input

| 输入 | 必需 / 可选 | 来源 | 可用条件 |
| --- | --- | --- | --- |
| 原始想法 / 用户诉求 | 必需 | 提出想法的人 | 保留原话，可追溯，不先改写 |
| 已知背景与约束 | 可选 | 人工口述或已有文档 | 有来源；缺失项记为 Unknowns |
| 已有项目文档 | 可选 | 项目工作区 | 只读作为 Context，不改写 |
| 人工可回答问题 | 必需 | Human owner | 每轮至少能回答一个关键问题 |

## Context

- 项目阶段：Idea / Discovery。
- 上游 Workflow：`None`（推荐路径起点）。
- 下游 Workflow：RES-001（仅在人工确认后成为候选，不自动启动）。
- 约束来源：[AGENTS.md](../../../AGENTS.md)、[Permission Policy](../../../system/permission-policy.md)、[Workflow Specification](../../../system/workflow-specification.md)。
- 已知边界：不替具体项目产生需求或技术方案，不改变 Math Visual Learning 等产品范围。

## Role

| 角色 | 职责 |
| --- | --- |
| Human owner | 提供原始想法与真实约束；逐轮回答一个问题；确认或修正 Idea Brief；决定是否交接 |
| AI executor | 原样记录、分类信息、识别并排序缺口、逐轮提问、探索替代解释与反方论点、生成 Brief 草稿、记录日志；不自行确认、不自动启动下游 |

## Execution Process

1. **理解原始想法**：逐字记录原始表述，确认理解一致｜证据：原始表述引用｜进入条件：Human 确认记录无误。
2. **分离事实、观察、假设与目标**：按 `Known Facts` / `Observations` / `Assumptions` / `Desired Outcomes` 四类归档，不得混写；`Unknowns` 单列｜证据：分类记录｜进入条件：四类均有条目或显式 `None`。
3. **识别并排序信息缺口**：列出 Unknowns 并按影响程度排序，选出本轮最高价值缺口及理由｜证据：缺口优先级说明｜进入条件：已选定本轮问题。
4. **每轮只问一个高价值问题**：只提出一个问题后停止，等待人工回答｜证据：问题与停止记录｜进入条件：收到该问题的回答；若人工持续不回答，进入 `Blocked` 并记录解除条件。
5. **根据回答更新问题理解**：把回答写入对应类别，更新缺口排序｜证据：更新的分类记录｜进入条件：可继续提问或进入步骤 6。
6. **探索替代解释与反方论点**：针对关键模糊点给出至少两种替代解释和至少一个反方论点，交人工判断；反方论点不得在无证据时被视为已证伪｜证据：备选解释与反方论点记录｜进入条件：人工给出判断或明确标为 Unknown。
7. **综合生成 Idea Brief**：按 Output 的全部 11 个必需章节生成草稿｜证据：草稿文件路径与版本｜进入条件：草稿提交人工。
8. **取得人工确认**：由 Human 确认或驳回；未确认时保持 `Review` / `Pending`｜证据：带时间戳的确认记录｜进入条件：状态为 `Confirmed`；否则不得交接。
9. **推荐下一步但不自动启动**：在 Brief 中写 `Recommended Next Step: RES-001`；仅建议，不执行｜证据：Brief 章节 + Execution Log｜进入条件：人工明确指示后才启动 RES-001。

## Constraints

- 不直接跳到产品设计、MVP 范围或架构。
- 不假设任何解决方案已被验证，不把建议写成决策。
- 不把假设或观察写成 Known Facts；事实 / 观察 / 假设 / 目标分离。
- 每次交互只提出一个关键问题，不批量追问，不自行补答案。
- 未经人工确认不定稿、不交接、不进入下游 Workflow。
- 不修改产品范围、已有决策记录或任务范围外文件。
- 未执行的验证不得声称通过；AI 自检不构成验收。

## Output

主产物（相对项目工作区根目录）：`brief/idea-brief.md`。必需章节：

| # | 章节 | 内容要求 |
| --- | --- | --- |
| 1 | Original Idea | 原样记录，不改写、不扩展 |
| 2 | Observations | 人工或 AI 观察到但尚未证实的现象，带来源或场景 |
| 3 | Known Facts | 已确认信息，带来源；无则写 `None` |
| 4 | Problem Hypotheses | 待验证的问题假设，含替代解释与反方论点，不写成事实 |
| 5 | Target Users | 目标用户假设或已确认对象，标明确认状态 |
| 6 | Usage Scenarios | 使用场景；缺失项移至 Unknowns |
| 7 | Desired Outcomes | 希望达成的结果，不写成功能方案 |
| 8 | Assumptions | 默认成立但未验证的前提 |
| 9 | Unknowns | 未回答问题，按重要性排序 |
| 10 | Risks | 已识别风险与影响，不臆造 |
| 11 | Recommended Next Step | 建议 `RES-001`；仅建议，不自动启动 |

支持产物：人工确认记录（含时间戳与状态 `Confirmed` / `Pending`）、逐轮问答与缺口排序记录、Execution Log。可保留“一句话问题陈述”和 `Explicit Exclusions` 作为附加字段，但不得替代上述 11 个必需章节。

## Evaluation

| # | 验收标准 | 所需证据 | 评估者 | 结果 |
| --- | --- | --- | --- | --- |
| 1 | Original Idea 可逐字追溯 | 原始表述引用 + Execution Log | Human | [ ] Pass / [ ] Fail |
| 2 | 事实 / 观察 / 假设 / 目标分离，且无混淆 | Brief + 分类记录 | Human | [ ] Pass / [ ] Fail |
| 3 | 每轮只问一个高价值问题，且缺口已排序 | 逐轮问答记录 + 缺口优先级说明 | Human | [ ] Pass / [ ] Fail |
| 4 | Brief 含全部 11 个必需章节 | `brief/idea-brief.md` | Human | [ ] Pass / [ ] Fail |
| 5 | 至少两种替代解释与一个反方论点被记录 | 步骤 6 记录 | Human | [ ] Pass / [ ] Fail |
| 6 | 人工确认状态为 `Confirmed` 且有时间戳 | 确认记录 | Human | [ ] Pass / [ ] Fail |
| 7 | 下一步仅为建议，未自动启动 RES-001 | Brief + Execution Log | Human | [ ] Pass / [ ] Fail |
| 8 | 未把假设写成事实，未产生需求或方案 | 评审记录 | Human | [ ] Pass / [ ] Fail |

未通过时状态进入 `Rejected`，由 Human 给出逐条驳回理由，仅在人工授权后返工。`Completed` 只能由 Human 写入；AI 自检、建议和确认请求记录不构成验收。

## Escalation

- 人工目标互相冲突，无法形成可评审的问题边界。
- 关键问题经两轮澄清仍缺失。
- 涉及预算、法务、隐私或超出项目授权的判断。
- 人工要求跳过澄清直接进入设计。
- 升级对象：Human owner；状态进入 `Escalated`；升级包包含原始想法、缺口排序、问答记录、候选解释与建议。

## Handoff

- **标准交接（canonical handoff）**：`CON-001 → Human Approval → RES-001`。`Human Approval` 为强制关卡，不可跳过、不可由 AI 代替。
- 仅当人工确认状态为 `Confirmed` 时，建议交接 [RES-001 Workflow](../../../workflows/RES-001-user-problem-research.md)（`User Problem Research`）；携带 Idea Brief、Known Facts、Assumptions、Desired Outcomes、Unknowns、Risks 和确认记录。
- 状态为 `Pending` / `Blocked` / `Review` 时不交接，不创建下游任务；**AI 不得自动执行 RES-001**。
- 人工明确指示启动 RES-001 后方可推进；[Workflow Registry](../../../system/workflow-registry.md) 中的路径是推荐关系，不是自动执行链。
- 取消或部分产物按 `Partial` 标注并保留，不删除证据。

## State

合法状态：`Not Started` · `Ready` · `In Progress` · `Blocked` · `Review` · `Rejected` · `Completed` · `Escalated` · `Cancelled`。

- 初始状态 `Not Started`；运行实例状态以 Execution Log 最后一条迁移为准。
- 状态定义与合法迁移见 [Workflow Specification §10](../../../system/workflow-specification.md)。
- `Review → Completed` 只能由 Human 执行；AI 自检、建议和确认请求的记录不等于人工确认。

## Execution Log

按时间追加，不覆写、不补造证据。字段：Timestamp / Actor / Action / From / To / Evidence / Result。

| Timestamp | Actor | Action | From | To | Evidence | Result |
| --- | --- | --- | --- | --- | --- | --- |
| `[YYYY-MM-DD HH:MM]` | AI | 记录原始想法并检查 Input | `Not Started` | `Ready` | 原始表述引用 + Input 检查记录 | 通过 / 阻塞 |
| `[YYYY-MM-DD HH:MM]` | AI | 开始第 1 轮分类与提问 | `Ready` | `In Progress` | 分类记录 + 问题记录 | 已提问并停止 |
| `[YYYY-MM-DD HH:MM]` | AI | 提交 Idea Brief 草稿 | `In Progress` | `Review` | `brief/idea-brief.md` + 自检记录 | 待人工确认 |
| `[YYYY-MM-DD HH:MM]` | Human | 逐条验收并确认 | `Review` | `Completed` | 验收记录 + 确认时间戳 | 通过 / 驳回 |
