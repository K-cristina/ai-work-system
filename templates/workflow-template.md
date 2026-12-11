# [Workflow Name]

- **Workflow ID**: `[PREFIX]-NNN`
- **Name**: [简短名称，例如 Idea Clarification]
- **Mode**: `[MODE-CON / MODE-RES / MODE-DES / MODE-DEL / MODE-AUT / MODE-ORC]`
- **Version**: `v0.1`
- **State**: `Not Started`
- **Canonical spec**: [Workflow Specification](../system/workflow-specification.md)

> 填写说明：以下 16 节对应规范字段，全部必填；无内容时写 `None` 或 `Not applicable` 并说明原因。`Version` 是文档元数据，不属于 16 个规范字段，版本变化规则见规范第 3.2 节。

## 1. Workflow ID

> **含义**：稳定唯一标识；**校验**：格式 `^[A-Z]{3}-[0-9]{3}$`、前缀合法、全仓库唯一、不复用。

`CON-002`

## 2. Name

> **含义**：人类可读的流程名称；**校验**：非空，同一 Mode 内不重名。

[例如：Scope Clarification]

## 3. Mode

> **含义**：所属工作方式，且只能一个；**校验**：必须是 [Mode Registry](../system/mode-registry.md) 中的 Mode ID。

`MODE-CON`

## 4. Trigger

> **含义**：启动事件或条件；**校验**：可判断，不使用“需要时”等模糊表述。

- 事件：[什么事件触发，来源是什么]
- 条件：[满足什么条件才启动]
- 前置状态：[例如 `Ready`]

## 5. Objective

> **含义**：完成后可观察的结果；**校验**：与 Evaluation 的验收标准对应。

[一句话说明产出什么结果，不写活动清单。]

## 6. Input

> **含义**：执行所需材料；**校验**：必需项可执行前检查，缺失则进入 `Blocked`，不补造。

| 输入 | 必需 / 可选 | 来源 | 可用条件 |
| --- | --- | --- | --- |
| [输入 1] | 必需 | [来源] | [检查条件] |
| [输入 2] | 可选 | [来源] | [检查条件] |

## 7. Context

> **含义**：项目阶段、已有决策、约束来源和相关文档；**校验**：链接可解析；无内容写 `None` 并说明原因。

- 项目阶段：[例如 Idea / Discovery]
- 上游 / 下游 Workflow：[ID 或 None]
- 相关决策：[链接或 None]
- 已知边界：[说明]

## 8. Role

> **含义**：责任角色及边界；**校验**：每个步骤都能对应明确角色。

- Human owner：[姓名或角色，负责确认与验收]
- AI executor：[负责执行、自检与记录]
- Other roles：[无则写 None]

## 9. Process

> **含义**：有序步骤、检查点与停止条件；**校验**：每步有执行者、产出 / 证据和进入下一步的条件。

1. [步骤 1]｜执行者：[角色]｜产出 / 证据：[内容]｜进入下一步条件：[条件]
2. [步骤 2]｜执行者：[角色] → 人工确认停点｜证据：[确认记录]
3. [步骤 3]｜执行者：[角色]｜产出：[内容]

## 10. Constraints

> **含义**：范围边界、禁止事项、权限限制；**校验**：每条可检查，不与 [Permission Policy](../system/permission-policy.md) 冲突。

- 不做：[明确排除项]
- 禁止：[明确禁止动作]
- 权限级别：[Read / Write / Execute / Approval Required]
- 范围外文件：[列出或写 None]

## 11. Output

> **含义**：可见产物；**校验**：可与 Execution Log 的提交记录对应。

| 产物 | 格式 / 路径 | 接收对象 |
| --- | --- | --- |
| [产物 1] | [路径或格式] | [角色 / Workflow ID] |

## 12. Evaluation

> **含义**：验收标准、证据与评估者；**校验**：标准可观察，最终接受由人工完成。

| # | 验收标准 | 所需证据 | 评估者 | 结果（待人工填写） |
| --- | --- | --- | --- | --- |
| 1 | [可勾选的标准] | [文件路径 / 记录] | Human | [ ] Pass / [ ] Fail |
| 2 | [可观察的标准] | [命令输出 / 评审记录] | Human | [ ] Pass / [ ] Fail |

未通过处理：[例如回到 `Rejected` 并按人工授权返工]

## 13. Escalation

> **含义**：超权限时的升级路径；**校验**：触发条件可识别，升级对象明确。

- 触发条件：[例如 需要预算决策 / 证据冲突 / 依赖长期不可用]
- 升级对象：[人工角色]
- 升级材料：问题、证据、候选选项、建议
- 升级期间状态：`Escalated`

## 14. Handoff

> **含义**：交接对象、条件与产物；**校验**：目标 ID 存在或为 `End`，不得隐式交接。

- 接收方：[Workflow ID 或 `End`]
- 前置条件：[例如 人工确认状态为 Confirmed]
- 携带产物：[列出产物与状态 `Final` / `Partial`]
- 未满足条件时：[停留在当前 Workflow，不交接]

## 15. State

> **含义**：当前执行状态；**校验**：取值必须为下列 9 个状态之一，且每次变化都有日志证据。

`Not Started`

合法状态：`Not Started` · `Ready` · `In Progress` · `Blocked` · `Review` · `Rejected` · `Completed` · `Escalated` · `Cancelled`

迁移规则见 [Workflow Specification](../system/workflow-specification.md#101-states) 与 [状态迁移表](../system/workflow-specification.md#102-allowed-transitions)。AI 自检或自我声明不能替代人工验收。

## 16. Execution Log

> **含义**：按时间追加的执行与状态迁移记录；**校验**：不覆写、时间顺序正确、每条迁移都有证据。

| Timestamp | Actor | Action | From | To | Evidence | Result |
| --- | --- | --- | --- | --- | --- | --- |
| [YYYY-MM-DD HH:MM] | [角色] | [动作] | `Not Started` | `Ready` | [输入检查记录路径] | [结果] |
| [YYYY-MM-DD HH:MM] | [角色] | [动作] | `Ready` | `In Progress` | [启动记录] | [结果] |
