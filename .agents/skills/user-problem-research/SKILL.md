---
name: user-problem-research
description: This skill implements RES-001 (User Problem Research). Use it when a human-confirmed Idea Brief must be investigated to determine whether a user problem actually exists, with traceable primary and secondary evidence. It never fabricates research and does not start MVP or DES-001 automatically.
agent_created: true
---

# RES-001 — User Problem Research (Skill)

- **Workflow ID**: `RES-001`
- **Name**: User Problem Research
- **Mode**: `MODE-RES`
- **Implements**: [RES-001 Workflow definition](../../../workflows/RES-001-user-problem-research.md)
- **Canonical rules**: [Workflow Specification v0.1](../../../system/workflow-specification.md)
- **Mode definition**: [MODE-RES](../../../system/modes/research.md)
- **Registry**: [Workflow Registry](../../../system/workflow-registry.md)
- **Authority**: 本 Skill 实现 RES-001。全局规则以 Canonical spec 为准，预期行为以 RES-001 Workflow 定义为准；若二者冲突，以 Workflow 定义为准。
- **Version**: 不设 Skill 版本号（按 git 规则，由提交历史记录变更；规范未定义 Skill 版本字段）。

## Objective

调查所提出的用户问题是否存在，理解其发生情境，并识别支持或反驳该问题的证据与仍有待回答的问题。

## Trigger

- 已有一份人工确认（`Confirmed`）的 Idea Brief，且从 CON-001 交接。
- 研究问题、目标用户假设和验证目标可被明确写出。
- 人工定义了来源边界与访问授权范围。
- 前置状态必须为 `Not Started` 或 `Ready`；未确认的 Idea Brief 不构成合法 Trigger，AI 不得自动执行 RES-001。

缺少已批准 Idea Brief 或无法定义研究问题时进入 `Blocked`，不得开始收集证据。

## Input

| 输入 | 必需 / 可选 | 来源 | 可用条件 |
| --- | --- | --- | --- |
| 已批准的 Idea Brief | 必需 | CON-001 交接产物 | 人工确认状态为 `Confirmed`，路径可追溯 |
| 待验证假设列表 | 必需 | Idea Brief | 每项假设可被证据检验 |
| 来源边界与访问授权 | 可选 | Human owner | 未授权来源不得使用；缺失时记录限制 |
| 目标用户与场景假设 | 可选 | Idea Brief | 标注为假设，不写成事实 |

## Context

- 项目阶段：Problem Validation / Discovery。
- 上游 Workflow：[CON-001](../../../workflows/CON-001-idea-clarification.md)，仅在人工确认后交接。
- 下游 Workflow：DES-001，仅在人工评审接受后成为候选，不自动启动。
- 约束来源：[AGENTS.md](../../../AGENTS.md)、[Permission Policy](../../../system/permission-policy.md)、[Workflow Specification](../../../system/workflow-specification.md)。
- 已知边界：不为推动下游而预先得出“问题已验证”的结论。

## Role

| 角色 | 职责 |
| --- | --- |
| Human owner | 确认研究问题与来源边界；提供访谈 / 数据授权；评审证据质量与结论；决定是否交接 |
| AI executor | 定义研究问题、收集并标注证据、识别矛盾、区分事实与解释、生成报告草稿、提交人工评审；不伪造证据、不自行批准 |

## Execution Process

1. **读取已批准的 Idea Brief**：核对确认状态、假设列表与来源边界｜证据：Brief 路径 + 确认记录｜进入条件：输入齐备，否则 `Blocked`。
2. **定义研究问题**：把假设转换为可检验的研究问题｜证据：研究问题清单｜进入条件：Human 确认问题范围。
3. **识别目标用户与研究边界**：明确对象、场景、纳入与排除项｜证据：范围与排除清单｜进入条件：边界可判断。
4. **建立研究方法与证据要求**：写明一手 / 二手来源、记录字段与质量判定标准｜证据：研究计划｜进入条件：方法不越过授权边界。
5. **收集相关一手与二手证据**：仅在授权范围内收集；未做的访谈或调查不得写入｜证据：逐条来源与原文引用｜进入条件：每条证据可溯源。
6. **记录来源与证据质量**：记录 URL、获取日期、来源类型（`Primary` / `Secondary`）与质量等级；二手资料不得标为一手｜证据：Evidence Log｜进入条件：无未标注来源的结论。
7. **识别相互矛盾的发现**：并列呈现冲突证据，不提前消解、不强行调和｜证据：Contradictory Evidence 记录｜进入条件：冲突已登记或明确写 `None`。
8. **区分事实、解释与假设**：每条结论标注 `Evidence` / `Interpretation` / `Hypothesis`，不得把解释写成事实｜证据：分类记录｜进入条件：无事实与解释混写。
9. **分析问题频率、严重程度与现有替代方案**：逐项给出证据支撑或标注证据不足｜证据：Findings + Alternatives 记录｜进入条件：三项均被覆盖。
10. **生成 Research Report**：按 Output 的全部 14 个必需章节输出草稿｜证据：报告文件路径｜进入条件：草稿提交人工。
11. **呈现未决问题与决策含义**：列出 Remaining Unknowns 与 Decision Required｜证据：报告章节｜进入条件：人工可据此判断下一步。
12. **请求人工评审**：提交报告与证据包，状态进入 `Review`，等待 Human 评审｜证据：评审请求记录｜进入条件：Human 评审后才可结束或交接；AI 不得自动启动 DES-001。

## Constraints

- 绝不伪造访谈、调查结果或数据来源；人工施压要求伪造时进入 `Escalated`。
- 绝不把二手研究呈现为一手研究；来源类型必须显式标注。
- 记录来源 URL 与获取日期；无 URL 的内部资料须记录可得性说明。
- 区分证据与解释，不得把 Interpretation 写成 Fact。
- 证据不足时不得声称问题已验证。
- 不自动启动 MVP / DES-001 设计；不修改产品范围或已有决策。
- 不访问未授权资料，不收集隐私数据用于非授权目的。
- 未实际执行的检索或访谈不得声称已完成。

## Output

主产物（相对项目工作区根目录）：`research/user-problem-research-report.md`。必需章节：

| # | 章节 | 内容要求 |
| --- | --- | --- |
| 1 | Research Objective | 与 Idea Brief 对应的研究目标 |
| 2 | Research Questions | 可检验的问题清单 |
| 3 | Scope and Exclusions | 纳入边界与明确排除项 |
| 4 | Target Users | 目标用户对象及其确认状态 |
| 5 | Research Methodology | 一手 / 二手方法、证据要求与质量判定 |
| 6 | Evidence Log | 来源 URL、获取日期、类型、引用、质量等级 |
| 7 | Findings | 逐条发现，标注 Evidence / Interpretation / Hypothesis |
| 8 | Contradictory Evidence | 冲突证据并列呈现，附来源 |
| 9 | Problem Validation | 支持 / 反驳 / 证据不足；不得越界下结论 |
| 10 | Existing Alternatives | 现有方案与替代方式及来源 |
| 11 | Limitations | 研究局限与授权约束 |
| 12 | Remaining Unknowns | 仍未回答的问题，按重要性排序 |
| 13 | Recommendations | 建议与理由，不写成已批准决策 |
| 14 | Decision Required | 需要人工决策的事项与选项 |

支持产物：研究计划、证据包、评审请求记录与 Execution Log。

## Evaluation

| # | 验收标准 | 所需证据 | 评估者 | 结果 |
| --- | --- | --- | --- | --- |
| 1 | 使用的 Idea Brief 状态为 `Confirmed` | Brief 路径 + 确认记录 | Human | [ ] Pass / [ ] Fail |
| 2 | 研究问题、范围与排除项明确 | 研究计划 + 报告章节 | Human | [ ] Pass / [ ] Fail |
| 3 | Evidence Log 含 URL / 日期 / 类型 / 质量 | 报告 Evidence Log | Human | [ ] Pass / [ ] Fail |
| 4 | 一手与二手证据未被混写或伪造 | 来源与引用记录 | Human | [ ] Pass / [ ] Fail |
| 5 | 冲突证据被记录且未被强行消解 | Contradictory Evidence | Human | [ ] Pass / [ ] Fail |
| 6 | 事实 / 解释 / 假设逐条分离 | Findings 分类记录 | Human | [ ] Pass / [ ] Fail |
| 7 | 频率、严重程度、替代方案均被分析或标为证据不足 | Findings + Alternatives | Human | [ ] Pass / [ ] Fail |
| 8 | 证据不足时未声称问题已验证 | Problem Validation | Human | [ ] Pass / [ ] Fail |
| 9 | 报告含全部 14 个必需章节 | 报告文件路径 | Human | [ ] Pass / [ ] Fail |
| 10 | 已请求人工评审且未自动启动 DES-001 | 评审请求 + Execution Log | Human | [ ] Pass / [ ] Fail |

未通过时状态进入 `Rejected`，由 Human 给出逐条驳回理由，仅在人工授权后返工。`Completed` 只能由 Human 写入；AI 自检、研究建议和评审请求不构成人工评审结论。

## Escalation

- 已批准的 Idea Brief 缺失、被驳回或与研究目标冲突。
- 关键证据互相矛盾且补充检索无法解决。
- 需要外部访谈、付费数据或隐私数据授权。
- 来源受限导致无法回答核心研究问题。
- 有人要求把二手研究写成一手证据或要求提前宣布验证通过。
- 升级对象：Human owner；状态进入 `Escalated`；升级包包含研究计划、证据冲突点、授权缺口、候选判断与建议。

## Handoff

- **上游交接（canonical handoff）**：`CON-001 → Human Approval → RES-001`。本 Skill 仅在 CON-001 经人工批准（`Human Approval`）并完成交接后由人工明确启动；AI 不得自动执行 RES-001。
- 仅在 Human 评审接受报告且证据充分时，建议交接 [DES-001 Workflow 定义](../../../system/workflow-registry.md#3-des-001-mvp-definition)（`MVP Definition`）；携带 Research Report、Evidence Log、Contradictory Evidence、Remaining Unknowns 与 Decision Required。
- 证据不足、人工驳回或状态为 `Review` 时不交接，不创建下游任务，不自动启动下游 Workflow。
- [Workflow Registry](../../../system/workflow-registry.md) 中的路径是推荐关系，不是自动执行链；启动 DES-001 必须由人工明确指示。
- 取消或阻塞时保留部分证据并标为 `Partial`，不删除失败记录。

## State

合法状态：`Not Started` · `Ready` · `In Progress` · `Blocked` · `Review` · `Rejected` · `Completed` · `Escalated` · `Cancelled`。

- 初始状态 `Not Started`；运行实例状态以 Execution Log 最后一条迁移为准。
- 状态定义与合法迁移见 [Workflow Specification §10](../../../system/workflow-specification.md)。
- `Review → Completed` 只能由 Human 执行；AI 自检、研究建议和评审请求不构成人工评审结论。

## Execution Log

按时间追加，不覆写、不补造证据。字段：Timestamp / Actor / Action / From / To / Evidence / Result。

| Timestamp | Actor | Action | From | To | Evidence | Result |
| --- | --- | --- | --- | --- | --- | --- |
| `[YYYY-MM-DD HH:MM]` | AI | 核对已批准 Idea Brief 与输入 | `Not Started` | `Ready` | Brief 路径 + 确认记录 | 通过 / 阻塞 |
| `[YYYY-MM-DD HH:MM]` | AI | 定义研究问题并开始收集证据 | `Ready` | `In Progress` | 研究计划 + Evidence Log | 已收集 / 阻塞 |
| `[YYYY-MM-DD HH:MM]` | AI | 提交 Research Report 草稿 | `In Progress` | `Review` | `research/user-problem-research-report.md` + 自检记录 | 待人工评审 |
| `[YYYY-MM-DD HH:MM]` | Human | 逐条验收并决定下一步 | `Review` | `Completed` | 评审记录 + 证据引用 | 通过 / 驳回 |
