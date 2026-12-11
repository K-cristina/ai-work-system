# Day 3 — Existing Skill Alignment Report

- **Task ID**: `DAY3-001`
- **Date**: 2026-12-11
- **Scope**: 检查 `.agents/skills/idea-clarification/SKILL.md` 与新的 [CON-001 Workflow](../../workflows/CON-001-idea-clarification.md) 的对齐情况。
- **Constraint**: 本任务不修改该 Skill；以下均为报告与建议，未执行。

## 1. Existing Alignment（已对齐）

| 项目 | 现状 |
| --- | --- |
| Workflow ID | Skill 已声明 `CON-001`，与注册表中 Day 1 的 ID 一致，保持兼容。 |
| 阶段与目标 | `Idea / Discovery` 与“把模糊想法变成可讨论、可验证的问题陈述”一致。 |
| Trigger | 收到未澄清想法、进入研究前确认边界，与新 Workflow 的 Trigger 一致。 |
| Input | 原始想法逐字保留、背景与约束不补造、已有文档只读，三项均对齐。 |
| 关键过程 | 已实现：记录原始表述、每轮一个问题、提问后停止等待、迭代更新、生成 Brief、请求人工确认、建议下一步但不执行。 |
| 约束 | 一次一问、不把假设写成事实、不臆造需求、不替人工确认、未验证不声称通过，均已写明。 |
| 交接 | 明确“人工确认后交给 `user-problem-research`，未确认不交接”。 |

## 2. Missing Requirements（缺口）

1. **信息分类缺一项**：Skill 分为 `Facts / Assumptions / Goals / Open Questions`，缺少 Day 3 要求的 `Observations`。
2. **信息缺口未显式排序**：有 Open Questions，但未要求“识别最重要的信息缺口”并排序本轮高价值问题。
3. **缺少替代解释与反方论点**：没有步骤 6 要求的至少两种解释和一个反方论点。
4. **Idea Brief 章节不足**：现有结构缺少 `Observations`、`Problem Hypotheses`、`Target Users`、`Usage Scenarios`、`Desired Outcomes`、`Unknowns`、`Risks` 七个必需章节。
   - `Goals` 可映射到 `Desired Outcomes`，`Open Questions` 可映射到 `Unknowns`，但映射后仍需补齐其余章节。
   - “一句话问题陈述”与 `Explicit Exclusions` 是有价值的附加字段，但不能替代必需章节。
5. **输出路径未指定**：未写明产物应为 `brief/idea-brief.md`（相对项目工作区根目录）。
6. **缺少 Day 2 规范要素**：没有 `State`、`Execution Log`、证据化完成规则；Acceptance Criteria 未绑定具体证据路径。
7. **交接命名漂移**：Skill 使用 `user-problem-research` 名称，新版使用 `RES-001` ID；功能一致但标识不统一。

## 3. Contradictions（矛盾）

- **未发现硬性矛盾**：没有要求跳跃设计、自动确认、伪造事实或直接启动下游 Workflow 的条款。
- **流程顺序差异**：Skill 写到“迭代直到可写出一句话问题陈述”即生成 Brief；新版要求在综合前加入“替代解释与反方论点”。这是步骤缺失，不是冲突，但会改变执行节奏。
- **分类口径差异**：Skill 用 `Open Questions` 承载未答问题，新版同时要求 `Observations` 与 `Unknowns`。若直接改名会丢失“观察”与“未知”的区分，需要新增而非简单替换。

## 4. Recommended Changes（建议，未执行）

1. 在分类中新增 `Observations`，并保留 `Facts / Assumptions` 的严格区分。
2. 新增“缺口排序”步骤，并在每轮提问时记录为何该问题最有价值。
3. 新增“替代解释与反方论点”步骤，结果写入 `Problem Hypotheses` / `Unknowns`。
4. 扩展 Idea Brief 为 11 个必需章节；保留现有“一句话问题陈述”和 `Explicit Exclusions` 作为附加字段。
5. 在 Skill 中写明输出路径、人工确认状态、`State` 与 `Execution Log` 证据要求。
6. 交接表述改为 `RES-001`，并注明推荐路径不是自动执行链。
7. 按 [Workflow Specification](../../system/workflow-specification.md#32-版本) 第 3.2 节，因 Process / Output 变更属于 major 级变化，修改前需人工批准并记录版本；Workflow 意图未变，建议保留 `CON-001` ID。

## 5. Conclusion

现有 Skill 可作为 CON-001 的**部分实现**：核心的“一次一问、事实/假设分离、人工确认后才交接”已经正确，但不足以覆盖 Day 3 的九个执行步骤和 11 个 Idea Brief 章节。建议作为下一个独立任务修订 Skill，本任务未改动任何 Skill 文件。
