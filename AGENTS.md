# AGENTS.md

## 1. Project Overview

- **Project**: AI Work System
- **Purpose**: 提供一套从想法澄清、用户问题研究、MVP 定义、任务执行到项目编排的工作约定与可复用技能。
- **Boundary**: 本仓库定义工作方式，不替具体项目产生需求或技术方案。

## 2. Working Rules

- 开始前先读 `AGENTS.md`、`README.md` 与 `system/` 下相关文档。
- 区分事实、假设与决策。
- 不臆造产品需求或技术方案。
- 每项任务须具备：Task ID、Objective、Inputs、Constraints、Expected Outputs、Acceptance Criteria。
- 未实际执行的测试不得声称通过。
- 如实报告未完成项与风险。

## 3. System Layout

- `system/`：系统级约定、模式注册表、流程注册表、权限策略。
- `.agents/skills/`：可复用技能定义。
- `templates/`：文档模板。
- `evaluations/`：测试用例与评估报告。
- `projects/`：具体项目工作区。

## 4. Change Rules

- 保持改动在任务范围内。
- 修改结构时同步更新 `README.md` 与相关注册表。
- 重要变更需记录理由。

## 5. Permission Rules

- 未经批准不删除主要目录或组件。
- 不提交密钥或敏感数据。
- 破坏性操作、外部发布、部署前需显式确认。
- 对可能无法撤销的操作先说明风险。
