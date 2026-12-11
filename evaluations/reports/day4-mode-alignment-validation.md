# DAY4-MODE-ALIGN — Mode 文档与 Workflow 对齐验证报告

- **Task ID**: `DAY4-MODE-ALIGN`
- **Date**: 2026-12-11
- **Branch**: `feat/day4-skill-implementation`
- **依据**: Source of Truth（规范 → Workflow → Skill，冲突时 Workflow 优先）；人工批准 DAY4-001 审计报告第 9 节第 5 项
- **Status**: 已对齐并验证；未 commit、未 push、未 merge

## 1. 背景

Day 2 的 `system/modes/conversation.md` 与 `system/modes/research.md` 保留了早期口径：CON-001 的 8 字段 Brief / 四类分类 / 7 步流程，RES-001 的 7 步流程 / `Facts / Opinions / Inferences` 分类。这些与已批准的 Workflow 定义（11/14 章节、9/12 步）冲突。按 Source of Truth，Workflow 为预期行为的权威来源，故直接对齐 Mode 文档。

## 2. 变更摘要

### conversation.md → CON-001

| 位置 | 原口径 | 对齐后 |
| --- | --- | --- |
| 元数据 | — | 新增 Authority 指向 CON-001 Workflow 定义 |
| §4 / §8 | Facts / Assumptions / Goals / Open Questions | Known Facts / Observations / Assumptions / Desired Outcomes + Unknowns 单列 |
| §8 AI 职责 | — | 补缺口排序、替代解释与反方论点 |
| §9 流程 | 7 步、8 字段 Brief | 9 步（与 CON-001 §9 一致），链接 §9 |
| §10 输入 | 缺「人工可回答问题」 | 补为必需项，缺输入进 `Blocked` |
| §11 输出 | 笼统「全部字段」 | `brief/idea-brief.md` + 11 必需章节 + 支持产物，链接 §11 |
| §12 约束 | 只写不进入 `user-problem-research` | 改为 RES-001 + 禁止自动执行 + 不把假设写成事实 |
| §13 完成标准 | 四类齐全 | 11 章节 + 替代解释/反方论点 + 不自动启动 |
| §15 交接 | 旧产物清单、旧名称 | 标准交接 `CON-001 → Human Approval → RES-001` + 人工强制关卡 + 与 §14 一致的产物清单 |

### research.md → RES-001

| 位置 | 原口径 | 对齐后 |
| --- | --- | --- |
| 元数据 | — | 新增 Authority 指向 RES-001 Workflow 定义 |
| §8 / §4 | Facts / Opinions / Inferences | Evidence / Interpretation / Hypothesis |
| §8 AI 职责 | — | 补来源 URL/日期/类型/质量、矛盾证据并列、三态不越界 |
| §9 流程 | 7 步 | 12 步（与 RES-001 §9 一致），链接 §9 |
| §10 输入 | 「一句话问题陈述」 | 「已批准的 Idea Brief（`Confirmed`）」，缺输入进 `Blocked` |
| §11 输出 | 笼统「调研结论」 | `research/user-problem-research-report.md` + 14 必需章节 + 支持产物，链接 §11 |
| §12 约束 | 不编造来源 / 不把观点写成事实 | 不伪造访谈、二手不冒充一手、记录 URL 与日期、不越界下结论 |
| §13 完成标准 | Facts/Opinions/Inferences | 三态结论 + 逐条标注 + 14 章节 + 人工评审边界 |
| §15 交接 | 直接交 DES-001/DES-002 | 上游标准交接 + 人工评审接受后才建议 DES-001 + 不自动启动 |

## 3. 验证结果

| 检查集 | 结果 |
| --- | --- |
| 两个 Mode 文档 16 节结构与 Mode ID 完整 | PASS |
| Authority 指向对应 Workflow | PASS |
| conversation.md：9 步流程、四类+Unknowns、替代解释/反方论点、输出路径、11 章节、标准交接 | PASS |
| research.md：12 步流程、Evidence/Interpretation/Hypothesis、来源类型、输出路径、14 章节、标准交接 | PASS |
| 输出章节与 Workflow §11 表逐条一致 | PASS |
| 旧口径（8 字段 Brief / 旧分类 / 旧流程步数）从 Mode 文档清除 | PASS |
| 范围控制：仅 2 个 Mode 文档 + 2 份 Day 4 状态报告变更；Skill / Workflow / 规范 / 测试用例零改动 | PASS |
| 全仓 Markdown 链接与锚点 | PASS（零断链） |

合计 **52/52 断言通过**。

## 4. 说明与残留

- 两份 Day 3 / Day 4 历史审计报告中对「旧口径风险」的描述已更新为「已解决」，并指向本报告；Day 3 对齐报告作为当时快照保持原样。
- `system/system-overview.md` 的 Main Flow 仍用 Skill 名（如 `idea-clarification`）而非 Workflow ID；此项属命名口径、非字段/步数冲突，不在本次授权范围，未改动。
- 输出路径仍按批准项 6 保持相对项目工作区根目录。
- 未 commit、未 push、未 merge；等待人工审阅。
