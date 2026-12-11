# MODE-RES — Research

- **Canonical spec**: [Workflow Specification](../workflow-specification.md)
- **Registry**: [Mode Registry](../mode-registry.md)
- **Authority**: 流程、输出与交接以 [RES-001 Workflow 定义](../workflow-registry.md#2-res-001-user-problem-research) 为准；本页描述 MODE-RES 的工作方式，不重复定义 Workflow 字段。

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
- 逐条标注 `Evidence` / `Interpretation` / `Hypothesis`，记录来源 URL、获取日期、类型与质量等级，不把解释写成事实。
- 并列呈现矛盾证据，不提前消解；证据不足时不下“已验证”结论。
- 对比现有方案与替代方式，说明取舍理由。
- 输出结构化结论，明确保留的不确定性。
- 把来源、证据与判断写入 Execution Log。

## 9. Standard execution process

1. 读取已批准的 Idea Brief：核对确认状态、假设列表与来源边界；输入不齐进入 `Blocked`。
2. 定义研究问题：把假设转换为可检验的问题，由 Human 确认范围。
3. 识别目标用户与研究边界：明确对象、场景、纳入与排除项。
4. 建立研究方法与证据要求：写明一手 / 二手来源、记录字段与质量判定标准。
5. 收集相关一手与二手证据：仅在授权范围内收集，未做的访谈或调查不得写入。
6. 记录来源与证据质量：URL、获取日期、类型（`Primary` / `Secondary`）与质量等级。
7. 识别相互矛盾的发现：并列呈现，不提前消解、不强行调和。
8. 区分事实、解释与假设：逐条标注 `Evidence` / `Interpretation` / `Hypothesis`。
9. 分析问题频率、严重程度与现有替代方案：逐项给出证据支撑或标注证据不足。
10. 生成 Research Report：按第 11 节全部必需章节输出草稿。
11. 呈现未决问题与决策含义：列出 Remaining Unknowns 与 Decision Required。
12. 请求人工评审：状态进入 `Review`，等待 Human 评审；AI 不得自动启动 DES-001。

本模式的实例流程以 [RES-001 §9](../../workflows/RES-001-user-problem-research.md) 为准。

## 10. Input requirements

| 输入 | 必需性 | 可用条件 |
| --- | --- | --- |
| 已批准的 Idea Brief | 必需 | CON-001 交接产物；状态 `Confirmed`、路径可追溯 |
| 待验证假设列表 | 必需 | 每项假设可被证据检验 |
| 来源边界与访问授权 | 可选 | 未授权来源不得使用 |
| 目标用户与场景假设 | 可选 | 标注为假设而非事实 |

缺少已批准 Idea Brief 或无法定义研究问题时进入 `Blocked`，不得开始收集证据。

## 11. Expected outputs

- Research Report，主产物路径 `research/user-problem-research-report.md`（相对项目工作区根目录），含 14 个必需章节：Research Objective、Research Questions、Scope and Exclusions、Target Users、Research Methodology、Evidence Log、Findings、Contradictory Evidence、Problem Validation、Existing Alternatives、Limitations、Remaining Unknowns、Recommendations、Decision Required。
- 支持产物：研究计划、证据包（Evidence Log：URL / 日期 / 类型 / 引用 / 质量等级）、评审请求记录、Execution Log。

完整定义见 [RES-001 §11](../../workflows/RES-001-user-problem-research.md)。

## 12. Constraints

- 绝不伪造访谈、调查结果或数据来源；无证据时明确写“证据不足”。
- 绝不把二手研究呈现为一手研究；来源类型必须显式标注。
- 记录来源 URL 与获取日期；区分证据与解释，不把 Interpretation 写成 Fact。
- 证据不足时不得声称问题已验证；不自动启动 DES-001。
- 不访问未授权资料，不收集隐私数据用于非授权目的。
- 不替人工做取舍决策；建议与决策分离。
- 不基于未验证结论修改产品范围或技术方案。
- 未执行的检索或访谈不得声称已完成。

## 13. Completion criteria

- 每条假设都有明确结论和至少一处可复核证据；结论为支持 / 反驳 / 证据不足三态之一。
- 证据已逐条标注 `Evidence` / `Interpretation` / `Hypothesis`，Evidence Log 含 URL / 日期 / 类型 / 质量等级。
- 矛盾证据被记录且未被强行消解；不确定性未被隐藏，Remaining Unknowns 与 Decision Required 已列出。
- 报告含全部 14 个必需章节；已请求人工评审且未自动启动 DES-001。
- 人工逐条验收并留下评审记录；`Completed` 仅由人工写入（见 [Evidence-Based Completion](../workflow-specification.md#8-evidence-based-completion-rules)）。

## 14. Escalation conditions

- 关键证据相互冲突且无法通过补充检索解决。
- 需要外部访谈、付费数据或隐私数据的授权。
- 研究结论与已批准决策冲突。
- 升级时进入 `Escalated`，附研究计划、证据冲突点和候选判断。

## 15. Handoff rules

- **上游交接（canonical handoff）**：`CON-001 → Human Approval → RES-001`。本 Workflow 仅在 CON-001 经人工批准并完成交接后由人工明确启动，AI 不得自动执行 RES-001。
- 人工评审接受报告且证据充分后 → 建议交接 [DES-001](../workflow-registry.md#3-des-001-mvp-definition)（`MVP Definition`）；携带 Research Report、Evidence Log、Contradictory Evidence、Remaining Unknowns 与 Decision Required。是否启动由人工明确指示，AI 不得自动启动。
- 证据不足 → 返回本 Workflow 补充研究，需人工授权返工。
- 人工驳回 → 状态 `Rejected`，按驳回记录修订后再提交；不把“证据不足”的结论当作已验证事实交接。
- 取消或阻塞时保留部分证据并标为 `Partial`，不删除失败记录。

## 16. Example workflows

| Workflow ID | Name | Definition | Skill |
| --- | --- | --- | --- |
| `RES-001` | User Problem Research | [Workflow Registry](../workflow-registry.md#2-res-001-user-problem-research) | [user-problem-research](../../.agents/skills/user-problem-research/SKILL.md) |

一个 Mode 可包含多个 Workflow；本表只列出当前已定义的实例。
