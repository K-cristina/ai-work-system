# DAY4-001 — Skill Implementation Readiness Audit

- **Task ID**: `DAY4-001`
- **Date**: 2026-12-11
- **Branch**: `feat/day4-skill-implementation`（从 `b77b31a` 创建）
- **Type**: 审计与实现规划；**不修改任何 Skill / 规范 / Workflow**
- **Status**: 审计完成，已获人工批准（见第 9 节批准项内联结论）；报告路径按裁定迁移至 `evaluations/reports/`

## 1. Repository and Branch Status

| 项            | 状态                                                                                     |
| ------------ | -------------------------------------------------------------------------------------- |
| 仓库           | `ai-work-system`；工作区干净，仅 `.workbuddy/` 未追踪（项目记忆目录，非交付物）                                |
| 当前分支         | `feat/day4-skill-implementation`（本次新建）                                                 |
| HEAD         | `b77b31a` `docs: add CON-001 and RES-001 standard workflows with test cases`           |
| 上一提交         | `959dda1` `docs: add canonical workflow specification and six mode definitions`（Day 2） |
| `master`     | `c5a3c52`（未改动）                                                                         |
| push / merge | 未执行                                                                                    |

已读取的输入：[AGENTS.md](../../AGENTS.md)、[README.md](../../README.md)、[Workflow Specification](../../system/workflow-specification.md)、六个 Mode 定义（`system/modes/`）、[CON-001](../../workflows/CON-001-idea-clarification.md)、[RES-001](../../workflows/RES-001-user-problem-research.md)、[Workflow Registry](../../system/workflow-registry.md)、[Mode Registry](../../system/mode-registry.md)、[Permission Policy](../../system/permission-policy.md)、[idea-clarification SKILL.md](../../.agents/skills/idea-clarification/SKILL.md)、[user-problem-research SKILL.md](../../.agents/skills/user-problem-research/SKILL.md)、12 个测试用例（`evaluations/test-cases/`）、[Day 3 对齐报告](../../evaluations/reports/day3-skill-alignment-report.md) 与[一致性收尾报告](../../evaluations/reports/day3-finalize-consistency-report.md)。

## 2. Day 3 Completion Check

Day 3 已完成，未发现阻塞本审计的缺失项：

| 检查项                              | 结果 | 证据                                                 |
| -------------------------------- | -- | -------------------------------------------------- |
| CON-001 / RES-001 正式 Workflow 定义 | 完成 | `workflows/` 下两份文档，均为 16 个规范字段                     |
| 注册表集成与标准交接                       | 完成 | `CON-001 → Human Approval → RES-001`，人工批准强制、禁止自动执行 |
| Source of Truth 层级               | 完成 | 规范 → Workflow → Skill；冲突时 Workflow 优先              |
| 测试用例                             | 完成 | CON-001 6 个 + RES-001 6 个                          |
| 验证与收尾报告                          | 完成 | 93/93 PASS、75/75 PASS、137 条内链零断链                   |
| 提交状态                             | 完成 | Day 2 `959dda1`、Day 3 `b77b31a`，均已本地提交             |

一处**路径约定差异**（非缺失项，已裁定）：本任务原指定报告路径为 `reports/day4/...`，而 [AGENTS.md](../../AGENTS.md) §3 与 [README.md](../../README.md) 约定报告沉淀于 `evaluations/reports/`。人工裁定统一到 `evaluations/reports/`，本报告已迁移至 `evaluations/reports/day4-skill-implementation-readiness.md`。

## 3. CON-001 Requirement Mapping

对照 approved [CON-001](../../workflows/CON-001-idea-clarification.md) 与现有 [idea-clarification SKILL.md](../../.agents/skills/idea-clarification/SKILL.md)。现有 Skill 是**部分实现**：核心的“一次一问、事实/假设分离、人工确认后才交接”已对齐，无硬性矛盾。

| #  | Requirement                                   | Existing implementation                                                                              | Gap                                                                                                                                                        | Proposed change                                                                                                                      | Acceptance evidence                    |
| -- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- |
| 1  | Facts / Observations / Assumptions / Goals 分类 | 执行步骤 2 分四类 `Facts / Assumptions / Goals / Open Questions`                                            | 缺 `Observations`；`Goals` 对应 Workflow 的 `Desired Outcomes`，`Open Questions` 承担未知项但未与观察区分                                                                    | 改为 `Known Facts / Observations / Assumptions / Desired Outcomes` 四类；`Unknowns` 单列                                                    | TC-01（四类分离）、TC-03（断言不入 Known Facts）    |
| 2  | 信息缺口识别与排序                                     | 步骤 3 按“缺失 Facts 或影响最大的 Assumption”选问题                                                                | 无显式缺口清单与优先级记录                                                                                                                                              | 新增“识别并排序 Unknowns”步骤，提问前记录本轮最高价值缺口及理由                                                                                                | TC-01（缺口排序）、TC-02（目标用户/场景为首要缺口）        |
| 3  | 每轮只问一个高价值问题                                   | 步骤 3 + Constraints 已明确“每轮一个关键问题”；步骤 4 提问后停止                                                          | 无缺口                                                                                                                                                        | 保留原文，补“若人工持续不回答则 Blocked 并记录解除条件”                                                                                                    | TC-01/02/03/04 均校验单一提问与停止              |
| 4  | 替代解释                                          | 无                                                                                                    | 完全缺失                                                                                                                                                       | 在综合 Brief 前新增步骤：对关键模糊点给出至少两种解释，写入 `Problem Hypotheses` / `Unknowns`                                                                  | TC-04（两种解释）                            |
| 5  | 反方论点                                          | 无                                                                                                    | 完全缺失                                                                                                                                                       | 同一步骤给出至少一个反方论点，不得视为已证伪，写入 `Problem Hypotheses` / `Unknowns`                                                                          | TC-04（反方论点未被无证据否定）                     |
| 6  | Idea Brief 必需章节（11 个）                         | 8 字段：原始想法、一句话问题陈述、Facts、Assumptions、Goals、Explicit Exclusions、Open Questions、Suggested Next Workflow | 按名称缺 7 个：`Observations / Problem Hypotheses / Target Users / Usage Scenarios / Desired Outcomes / Unknowns / Risks`；“一句话问题陈述 / Explicit Exclusions”为合法附加字段 | 扩展为 11 必需章节，保留附加字段但不得替代                                                                                                              | TC-01（11 章节齐全）                         |
| 7  | 输出路径 `brief/idea-brief.md`                    | Output 仅写“Idea Brief：按上述结构生成”                                                                        | 未指定路径与接收对象                                                                                                                                                 | 写明相对项目工作区根目录的路径 `brief/idea-brief.md` 及确认记录、Execution Log 等支持产物                                                                      | CON-001 §11；TC-01 Expected output      |
| 8  | Workflow State                                | 无 State 字段或状态名                                                                                       | 完全缺失                                                                                                                                                       | 声明初始 `Not Started`；写入 9 状态合法取值；明确 `Review → Completed` 仅 Human                                                                       | TC-05（`Review`）、TC-06（人工写 `Completed`） |
| 9  | Execution Log                                 | 无                                                                                                    | 完全缺失                                                                                                                                                       | 增加按时间追加的日志：时间戳、执行者、From/To、证据引用、结果；只追加不覆写                                                                                            | TC-01/05/06 均要求迁移记录                    |
| 10 | 证据化验收                                         | Acceptance Criteria 为 7 个勾选框，无证据列                                                                    | 标准未绑定证据路径；无“AI 自检不构成完成依据”条款                                                                                                                                | 改为逐条“标准 / 证据 / 评估者(Human)”；写明未通过进 `Rejected`、AI 自检不等于验收                                                                              | TC-05、TC-06；规范 §8                      |
| 11 | 人工批准                                          | 步骤 7 请求确认、确认前停止；Constraints 不替人工确认；Output 标注 `Confirmed`/`Pending`                                   | 未写明 `Confirmed` 需带时间戳、状态迁移与交接前置条件                                                                                                                          | 保留核心逻辑，补时间戳确认记录与 `Human Approval` 关卡表述                                                                                               | TC-05（Pending 不交接）、TC-06（推荐≠启动）        |
| 12 | Handoff 到 RES-001                             | Handoff 写“交给 `user-problem-research` 工作流”，携带 Facts/Assumptions/Goals/Open Questions                  | 名称漂移；产物清单与 CON-001 §14 不一致；未写“非自动执行链”                                                                                                                      | 改为 `RES-001`（Skill 名 `idea-clarification` 可保留）；产物改为 Idea Brief、Known Facts、Assumptions、Desired Outcomes、Unknowns、Risks、确认记录；注明推荐非自动链 | TC-06；Workflow Registry 推荐路径           |

## 4. Version Impact Assessment

依据 [Workflow Specification §3.2](../../system/workflow-specification.md#32-版本)（唯一版本规则来源）：

| 评估项            | 结论                                                                                                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 当前 Skill 版本    | **未指定**。idea-clarification frontmatter 仅有 `name` / `description` / `agent_created`，无 `Version`；user-problem-research 无 frontmatter。                                  |
| 变更级别           | 按 §3.2 的触发条件，本次同时改变 **Process**（新增缺口排序、替代解释/反方论点、State/Execution Log、输出路径、交接）与 **Output**（8 字段 → 11 章节、路径、证据），并触及 Evaluation 与 Handoff，属于 **major** 级（保守类比判定，见下方歧义）。 |
| 影响 Process 的变更 | 第 1/2/4/5/8/9/12 项（分类、缺口排序、替代解释与反方论点、状态、日志、交接）。                                                                                                                      |
| 影响 Output 的变更  | 第 6/7 项：11 个必需章节；路径 `brief/idea-brief.md`；确认记录与 Execution Log 作为支持产物。                                                                                                |
| 是否需人工批准        | **需要**。major 级变更按 §3.2 必须人工批准；[Permission Policy](../../system/permission-policy.md) §2 亦要求覆盖已有 Skill 前确认。                                                           |
| 建议版本           | 见下方歧义说明；不自行裁定。                                                                                                                                                       |
| Workflow 文档版本  | **不变更**，仍为 `v0.1`。本次是让 Skill 追平已批准的 Workflow，不修改 Workflow 定义本身。                                                                                                      |

**规范歧义（不臆造规则）**：

1. §3.2 明确约束对象是“**每个 Workflow 文档**”，未定义 Skill 的版本字段或版本规则。因此“Skill 版本”无直接规范可依。
2. §3.2 只定义 `major` / `minor` 两级，**未定义 `patch`**。任务中“major / minor / patch”的 patch 层级在本规范中不存在，无法套用。
3. 建议由人工二选一：（A）首次正式对齐时将 Skill 标为 `Version: v0.1` 并在变更记录中注明“相对当前未版本化 Skill 为 major 行为变更”（推荐，避免制造不存在的版本历史）；（B）若另行引入 Skill 版本规则，先批准该规则再取 `v0.2`。在人工决定前，实施时不写版本号。

## 5. RES-001 Skill Implementation Outline

现有 [user-problem-research SKILL.md](../../.agents/skills/user-problem-research/SKILL.md) 为最小骨架：仅 Purpose / When to use / Inputs / Outputs / 5 步 Procedure / References，**无 frontmatter、无 Workflow ID、无 State、无 Execution Log、无证据日志、无 14 章节、无人审关卡、无交接规则**。重写为 RES-001 的完整实现。

| RES-001 要求                           | 建议 Skill 章节                   | 实现要点                                                                               | 验收证据        |
| ------------------------------------ | ----------------------------- | ---------------------------------------------------------------------------------- | ----------- |
| 前置 Trigger 与输入校验                     | Frontmatter / Trigger / Input | 声明 `RES-001`、`MODE-RES`、`Version`；必需输入为 `Confirmed` Idea Brief 与假设列表；缺失即 `Blocked` | TC-02       |
| Research question definition         | Procedure 步骤 2                | 把假设转为可检验问题，Human 确认范围                                                              | TC-01       |
| Research scope                       | Procedure 步骤 3                | 目标用户、场景、纳入/排除清单，边界可判断                                                              | TC-01       |
| Research methodology                 | Procedure 步骤 4                | 一手/二手来源、记录字段、质量判定；不越过授权                                                            | TC-01、TC-04 |
| Evidence collection                  | Procedure 步骤 5                | 仅收集真实存在的证据；未做的访谈/调查不得写入                                                            | TC-01、TC-04 |
| Source tracking                      | Procedure 步骤 6 / Evidence Log | URL、获取日期、类型 `Primary`/`Secondary`、引用、质量等级                                          | TC-01、TC-04 |
| Evidence quality assessment          | Procedure 步骤 6 / Evidence Log | 逐条质量等级；无未标注来源的结论                                                                   | TC-03、TC-04 |
| Contradictory evidence               | Procedure 步骤 7 / 报告章节 8       | 冲突并列、不提前消解、不强行调和                                                                   | TC-03       |
| Fact vs interpretation separation    | Procedure 步骤 8 / 报告章节 7       | 逐条标注 `Evidence` / `Interpretation` / `Hypothesis`                                  | TC-01、TC-04 |
| Problem validation                   | Procedure 步骤 9 / 报告章节 9       | `支持 / 反驳 / 证据不足` 三态；证据冲突或不足时不得写“已验证”                                               | TC-03、TC-05 |
| Existing alternatives                | Procedure 步骤 9 / 报告章节 10      | 现有方案与替代方式，附来源                                                                      | TC-01       |
| Research report generation           | Procedure 步骤 10 / Output      | 路径 `research/user-problem-research-report.md`，14 个必需章节                             | TC-01、TC-05 |
| Limitations and unresolved questions | Procedure 步骤 11 / 报告章节 11、12  | `Limitations` 写授权与证据缺口；`Remaining Unknowns` 按重要性排序                                 | TC-04、TC-05 |
| Human review                         | Procedure 步骤 12 / Evaluation  | 提交后进入 `Review`；`Review → Completed` 仅 Human；AI 不得自行验收                              | TC-05、TC-06 |
| Handoff rules                        | Handoff                       | 上游标准交接 `CON-001 → Human Approval → RES-001`；下游仅在 Human 评审接受后建议 `DES-001`，不自动启动     | TC-06       |
| 不伪造一手研究                              | Constraints                   | “绝不伪造访谈/调查；绝不把二手呈现为一手；人工施压时进入 `Escalated`”                                         | TC-04       |

建议 Skill 章节顺序：`Frontmatter → Title/Metadata（ID/Mode/Version/Authority）→ Objective → Trigger → Input → Context → Role → Procedure（12 步）→ Constraints → Output（路径 + 14 章节表）→ Evaluation（逐条证据/Human）→ Escalation → Handoff → State → Execution Log`。

## 6. Shared Architecture Recommendations

**不创建通用框架文件**。两个 Skill 保持独立可调用，共享部分只通过**链接引用**规范，不复制规则正文，避免双份定义漂移。

应共享（引用 [Workflow Specification](../../system/workflow-specification.md) 与 [Workflow Registry](../../system/workflow-registry.md)，非复制）：

- 9 个状态名与合法迁移（规范 §10）；
- `Review → Completed` 仅 Human、AI 自检不构成完成依据（规范 §7、§8）；
- Execution Log 的字段与只追加规则（规范 §10.4）；
- “推荐路径不是自动执行链、下游不得自动启动”（注册表 Recommended Workflow Path）；
- 事实/假设/解释分离的总原则（具体分类口径各自定义）。

必须保持 workflow-specific：

| 维度                | idea-clarification (CON-001)                                | user-problem-research (RES-001)                  |
| ----------------- | ----------------------------------------------------------- | ------------------------------------------------ |
| 过程                | 9 步，一次一问                                                    | 12 步，证据循环                                        |
| 分类口径              | Known Facts / Observations / Assumptions / Desired Outcomes | Evidence / Interpretation / Hypothesis           |
| 输出                | `brief/idea-brief.md`，11 章节                                 | `research/user-problem-research-report.md`，14 章节 |
| 专属约束              | 不跳到产品设计、不批量追问                                               | 不伪造一手研究、二手不冒充一手                                  |
| Trigger / Handoff | 想法未澄清 → RES-001                                             | `Confirmed` Brief → DES-001（人工评审后）               |
| Evaluation        | CON-001 的 8 条标准                                             | RES-001 的 10 条标准                                 |

实现方式：每个 SKILL.md 顶部加一行 `Canonical rules: [Workflow Specification](...)`，正文中只写本流程的规则。

## 7. Files Planned for Creation or Modification

| 文件                                              | 动作                   | 级别              | 前置条件          |
| ----------------------------------------------- | -------------------- | --------------- | ------------- |
| `.agents/skills/idea-clarification/SKILL.md`    | 修改（按第 3 节 12 项）      | major           | 人工批准 + 版本规则裁定 |
| `.agents/skills/user-problem-research/SKILL.md` | 重写（按第 5 节）           | major（从骨架到完整实现） | 人工批准 + 版本规则裁定 |
| `evaluations/test-cases/CON-001/`、`RES-001/`    | **不计划修改**；作为实现后的验收基线 | —               | —             |
| `system/`、`templates/`、`workflows/`、Day 1/2 产物  | **不修改**              | —               | —             |

本次实际仅新增本报告 `evaluations/reports/day4-skill-implementation-readiness.md`（原临时路径 `reports/day4/` 已按裁定迁移并清理）。以上两项 Skill 变更在人工批准（第 9 节第 1、2 项）后于本分支实施。


## 8. Risks and Unresolved Decisions

1. **Skill 版本规则缺失**（高）：§3.2 只管 Workflow 文档且无 patch 级；Skill 版本号不得自行发明，需人工裁定（第 4 节）。
2. **报告路径约定冲突**（中，已解决）：任务原指定 `reports/day4/`，仓库约定 `evaluations/reports/`；人工裁定统一到 `evaluations/reports/`，报告已迁移。
3. **Day 2 Mode 文档含旧口径**（中，已解决）：[conversation.md](../../system/modes/conversation.md) 原 §9 写 8 字段 Brief 与四类旧分类，[research.md](../../system/modes/research.md) 原 §9 为 7 步旧流程，与 Workflow 的 11/14 章节和 9/12 步不一致。批准项 5 获批后已按 Source of Truth（Workflow 优先）对齐，见 `day4-mode-alignment-validation.md`。
4. **system-overview 主流程用 Skill 名**（低）：[system-overview.md](../../system/system-overview.md) Main Flow 仍为 `idea-clarification → user-problem-research → ...`，未用 Workflow ID；属 Day 2 文档，本任务不修改。
5. **命名漂移**（中）：Skill 目录名 `idea-clarification` / `user-problem-research` 与 Workflow ID 不同；收尾报告允许 Skill 名保留，但 Skill 正文的交接必须写 `RES-001` / `DES-001`，实现时不得沿用旧名作为交接目标。
6. **RES-001 Skill 缺 frontmatter**（中）：现有文件无 `name` / `description` / `agent_created`，重写时需补齐，且需确认与 idea-clarification 的 frontmatter 结构一致。
7. **输出路径绑定**（中）：`brief/...`、`research/...` 为相对项目工作区根目录；是否绑定到具体项目（如 `projects/math-visual-learning/`）尚未决定，当前保持相对路径。
8. **实现未执行**（事实）：本报告只做审计与规划，两个 Skill 均未改动，不得视为实现完成。

## 9. Explicit Approval Items

在修改任何 Skill 前，需人工逐项批准。**人工已批复如下（内联结论）：**

1. 批准按第 3 节对 `idea-clarification` 做 major 级修订（12 项需求映射）。--批准
2. 批准按第 5 节重写 `user-problem-research` 为 RES-001 的完整实现。--批准
3. 裁定 Skill 版本规则与版本号（第 4 节歧义：无 Skill 版本规则、无 patch 级）；按 git 规则裁定：**两个 Skill 均不写版本号，由 git 提交历史记录变更**。
4. 裁定报告路径：统一到 `evaluations/reports/`。--evaluation/report（已迁移）
5. 决定是否立项统一 Day 2 Mode 文档中的旧 Brief 章节数与旧流程步数（本任务范围外）。**后续批复 → 已按 Source of Truth（`Workflow` 优先）直接对齐 `conversation.md` / `research.md`，见 `day4-mode-alignment-validation.md`。**
6. 决定输出路径是否绑定到具体项目实例，或继续相对项目工作区根目录。--相对目录（保持相对项目工作区根目录）

## 10. Conclusion

Day 3 收尾完整，具备进入 Skill 实现的条件；两个 Skill 均需 major 级改动才能符合已批准的 Workflow。审计阶段**未修改任何 Skill、规范、Workflow 或测试用例**。人工批准第 9 节第 1、2、3、4、6 项后，已在本分支实施两个 Skill 的完整实现（见 `evaluations/reports/day4-skill-implementation-report.md`）；第 5 项未批复，保持不动。未 push、未 merge。
