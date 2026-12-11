# Workflow Registry

本清单登记已有 Workflow 及其 ID。字段定义、校验规则和状态迁移以 [Workflow Specification](workflow-specification.md) 为准；Mode 索引见 [Mode Registry](mode-registry.md)。Workflow ID 稳定不复用，Mode 与 Workflow 不要求一对一。

## Source of Truth（权威层级）

文档冲突时按以下层级裁决，低层不得覆盖高层：

1. [Workflow Specification](workflow-specification.md) 定义**全局规则**：字段、ID、版本、状态与迁移、人工审批边界、证据化完成。
2. [Workflow 定义](../workflows/) 定义**具体流程的预期行为**：Trigger、Input、Process、Output、Evaluation、Escalation、Handoff。本注册表中的条目是索引，不替代定义文档。
3. [Skills](../.agents/skills/) **实现其对应的 Workflow**。Skill 名称可保留历史命名（例如 `idea-clarification`、`user-problem-research`），但实现必须映射到稳定的 Workflow ID（分别为 CON-001、RES-001）。
4. 当 Skill 与已批准的 Workflow 冲突时，**以 Workflow 为准**：Skill 的行为描述、交接命名或步骤不得凌驾于 Workflow 定义；Skill 需按 Workflow 修订，修订本身按权限策略单独审批。

本注册表中 `原名` / `技能` 字段记录历史名称与实现位置，不构成 Workflow 身份。Workflow 身份以 `ID + 标准名称` 为准：CON-001 = Idea Clarification，RES-001 = User Problem Research。

## 1. CON-001 Idea Clarification

- **Workflow ID**: `CON-001`
- **Name**: Idea Clarification
- **Mode**: `MODE-CON`
- **Definition**: [workflows/CON-001-idea-clarification.md](../workflows/CON-001-idea-clarification.md)
- **Output**: `brief/idea-brief.md`（相对项目工作区根目录）

**目标**：把模糊想法转化为清晰、可验证的问题陈述。

**输入**
- 原始想法或用户诉求
- 已知约束与背景

**步骤**
1. 复述想法，确认理解一致。
2. 追问目标、用户、场景和成功标准。
3. 识别隐含假设与风险。
4. 输出一句话问题陈述。

**输出**
- 明确的问题定义
- 待验证假设列表
- 下一步建议

**技能**：`.agents/skills/idea-clarification/`

---

## 2. RES-001 User Problem Research

- **Workflow ID**: `RES-001`
- **Name**: User Problem Research
- **Mode**: `MODE-RES`
- **Definition**: [workflows/RES-001-user-problem-research.md](../workflows/RES-001-user-problem-research.md)
- **Output**: `research/user-problem-research-report.md`（相对项目工作区根目录）

原名 `market-research`。

**目标**：验证用户问题是否真实存在，并了解现有解决方案。

**输入**
- 问题陈述
- 目标用户与场景假设

**步骤**
1. 定义研究问题和信息来源。
2. 调研目标用户与使用场景。
3. 分析现有方案和替代方式。
4. 汇总事实、观点与不确定性。

**输出**
- 调研结论
- 证据摘要
- 待验证问题

**技能**：`.agents/skills/user-problem-research/`

---

## 3. DES-001 MVP Definition

- **Mode**: `MODE-DES`

原名 `product-definition`。

**目标**：在研究证据基础上定义最小可行产品范围与验收标准。

**输入**
- 调研结论
- 用户目标与约束

**步骤**
1. 明确目标用户和核心使用场景。
2. 划定 MVP 范围与不做什么。
3. 定义关键能力和验收标准。
4. 记录产品层面的关键决策。

**输出**
- MVP 定义文档
- 范围清单
- 验收标准

**技能**：`.agents/skills/mvp-definition/`

---

## 4. DES-002 Architecture Design

- **Mode**: `MODE-DES`

**目标**：把产品需求转化为可落地的系统结构和关键技术方案。

**输入**
- 产品定义
- 技术约束与质量要求

**步骤**
1. 识别核心模块与边界。
2. 设计数据流和接口关系。
3. 评估关键技术选型。
4. 记录架构决策与风险。

**输出**
- 架构图或模块说明
- 技术选型与理由
- 架构决策记录

---

## 5. DEL-001 Task Execution

- **Mode**: `MODE-DEL`

**目标**：按任务契约高质量完成具体工作。

**输入**
- 任务契约
- 相关设计与上下文

**步骤**
1. 确认任务目标和验收标准。
2. 拆解执行步骤并识别依赖。
3. 实现并持续自检。
4. 按契约提交产出。

**输出**
- 符合验收标准的产出
- 执行过程中的问题记录

**技能**：`.agents/skills/task-execution/`

---

## 6. DEL-002 Quality Review

- **Mode**: `MODE-DEL`

**目标**：检查产出是否满足契约要求，并沉淀改进项。

**输入**
- 任务产出
- 任务契约与验收标准

**步骤**
1. 对照验收标准逐项检查。
2. 记录发现的问题与证据。
3. 按严重程度分类并给出评分。
4. 提炼可复用的改进项。

**输出**
- 评估报告
- 问题与失败记录
- 改进建议

---

## 7. AUT-001 Project Automation

- **Mode**: `MODE-AUT`

**目标**：把重复工作固化为可复用流程或脚本。

**输入**
- 已稳定执行的任务
- 明确的规则与边界

**步骤**
1. 识别重复环节。
2. 抽象输入、规则和输出。
3. 固化为技能、模板或脚本。
4. 记录失败案例并持续优化。

**输出**
- 自动化技能或脚本
- 使用说明
- 失败记录

**技能**：`.agents/skills/project-automation/`

---

## 8. ORC-001 Project Orchestration

- **Mode**: `MODE-ORC`

**目标**：协调多阶段、多角色、多任务的项目推进。

**输入**
- 项目目标与阶段划分
- 任务依赖关系

**步骤**
1. 拆解阶段与任务依赖。
2. 为每步指定模式和负责人。
3. 设置检查点与同步机制。
4. 汇总状态并推动下一步。

**输出**
- 项目推进计划
- 状态汇总
- 风险与阻塞项

**技能**：`.agents/skills/project-orchestration/`

## Recommended Workflow Path

[CON-001](../workflows/CON-001-idea-clarification.md) → **Human Approval** → [RES-001](../workflows/RES-001-user-problem-research.md) → **Human Review** → [DES-001](#3-des-001-mvp-definition)

- 标准交接（canonical handoff）：**CON-001 → Human Approval → RES-001**。`Human Approval` 是强制关卡，人工确认（状态 `Confirmed`）之前不得交接，AI 不得自动执行 RES-001。
- 这是一条**推荐路径**，描述产物与审批关系，不是自动执行链。每一步都必须满足下游 Workflow 的 Trigger，并由人工明确决定启动；AI 不得因上游完成而自动进入下游。DES-001 当前仅在本注册表定义，尚未创建独立 Workflow 文档。
- 历史名称（如 Skill 中的 `user-problem-research`、`market-research`）仅作向后兼容标识；权威身份始终是本节使用的 Workflow ID 与标准名称，见 [Source of Truth](#source-of-truth权威层级)。
