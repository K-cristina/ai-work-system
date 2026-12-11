# Workflow Specification (v0.1)

- **Spec ID**: SPEC-WF-001
- **Version**: v0.1
- **Status**: Proposed（待人工批准）
- **Scope**: AI Work System v0.1；一名人工执行者 + 一个主 AI 执行环境
- **Related**: [System Overview](system-overview.md) · [Mode Registry](mode-registry.md) · [Workflow Registry](workflow-registry.md) · [Permission Policy](permission-policy.md) · [Workflow Template](../templates/workflow-template.md)

## 1. Purpose and Scope

本文件是 AI Work System 中 Workflow 的**唯一规范来源（canonical specification）**。它定义：

1. 一个 Workflow 必须声明哪些字段，以及每个字段如何校验；
2. Workflow ID 的命名与版本规则；
3. Workflow 执行原则、人工审批边界和证据化完成规则；
4. 失败、异常与升级处理方式；
5. Workflow 生命周期的 9 个状态及允许的迁移条件。

本规范不定义具体产品需求、技术方案或六个模式的完整技能包。模式定义见 [Mode Registry](mode-registry.md)，已有流程清单见 [Workflow Registry](workflow-registry.md)。

## 2. Conceptual Boundaries

| 概念           | 定义                                                | 不是                   |
| ------------ | ------------------------------------------------- | -------------------- |
| **Mode**     | 工作方式：规定一类工作如何思考、分工、推进和交接。                         | 不是一个具体流程，也不是执行引擎。    |
| **Workflow** | 端到端流程：从 Trigger 到 Output / Handoff 的完整、可验收过程。     | 不是一次对话，也不是一个技能文件。    |
| **Skill**    | 可复用能力包：为某类 Workflow 提供方法、模板、参考资料或脚本。              | 不是 Workflow 的唯一实现方式。 |
| **Tool**     | 可执行能力：被 Skill 或执行者调用的具体命令、脚本、API 或检查器。            | 不是流程状态，也不是审批人。       |
| **Protocol** | 操作规则：约束动作如何执行的约定，例如本规范、权限策略、决策记录格式。               | 不是某一次执行实例。           |
| **State**    | Workflow 执行状态：当前实例在生命周期中的位置，取值为第 10 节定义的 9 个状态之一。 | 不是验收结论，也不是 AI 的自我声明。 |

关系规则：

- 一个 **Mode 可包含多个 Workflow**；一个 Workflow 必须且只能归属一个 Mode。
- 一个 **Workflow 可由一个或多个 Skill 实现**；一个 Skill 可服务于多个 Workflow。
- 一个 **Skill 可使用多个 Tool**；一个 Tool 也可被多个 Skill 使用。
- **禁止强制一对一映射**：不得因为某个模式存在就要求新建同量 Workflow，也不得因为某个 Skill 存在就要求新建同名 Workflow。
- Workflow 的生命周期状态由本规范统一管理，不由 Skill 或 Tool 自行定义。
- Protocol 约束 Workflow、Skill 和 Tool 的使用方式；State 记录某次 Workflow 实例的执行进度。

## 3. Workflow ID 命名与版本规则

### 3.1 ID 命名

格式：`<MODE-PREFIX>-<NNN>`

- `<MODE-PREFIX>` 取自所属 Mode：`CON`、`RES`、`DES`、`DEL`、`AUT`、`ORC`。
- `<NNN>` 为三位十进制序号，从 `001` 开始，在同一前缀内递增。
- 示例：`CON-001`（Day 1 已有的 idea-clarification）、`RES-001`、`DES-001`、`DEL-001`、`AUT-001`、`ORC-001`。
- 校验要求：匹配 `^[A-Z]{3}-[0-9]{3}$`；前缀必须是六个合法前缀之一；全仓库唯一；ID 一旦分配不再复用。
- 已有 ID 保持兼容：`CON-001` 继续指向 idea-clarification Workflow，不因本规范发布而重命名。

### 3.2 版本

- 每个 Workflow 文档在标题下的元数据区声明 `Version`，格式为 `v<major>.<minor>`；v0.1 阶段初始版本为 `v0.1`。
- `minor` 递增：措辞、示例、链接、非语义步骤说明变化，且不改变输入要求、输出、验收标准、状态迁移或审批边界。
- `major` 递增：改变 Objective、必需 Input、Output、Evaluation / 验收标准、Human approval boundary、State 迁移或 Handoff 目标。
- `major` 变更必须由人工批准；若 Workflow 意图发生实质改变，应分配新 ID 并将旧文档标记为 `Superseded by <new-id>`。
- 版本变化必须写入 Execution Log；不得静默覆盖历史版本。

## 4. Canonical Fields（规范字段）

以下 16 个字段构成完整的 Workflow 定义。字段名保持稳定，不得用同义词替代。

### 4.1 Workflow ID

- **Meaning**：Workflow 的稳定唯一标识，用于任务、日志和交接引用。
- **Required**：必需。
- **Expected content**：符合第 3.1 节格式的单个 ID。
- **Validation**：格式合法、前缀合法、全仓库唯一、未被复用。

### 4.2 Name

- **Meaning**：人类可读的流程名称。
- **Required**：必需。
- **Expected content**：简短、描述动作或结果的名称，如 `Idea Clarification`。
- **Validation**：非空；同一 Mode 内不重名；不使用 ID 代替名称。

### 4.3 Mode

- **Meaning**：该 Workflow 所属的工作方式。
- **Required**：必需，且只能一个。
- **Expected content**：`MODE-CON`、`MODE-RES`、`MODE-DES`、`MODE-DEL`、`MODE-AUT`、`MODE-ORC` 之一。
- **Validation**：值必须存在于 [Mode Registry](mode-registry.md)；不得同时填多个 Mode。

### 4.4 Trigger

- **Meaning**：启动该 Workflow 的具体事件或条件。
- **Required**：必需。
- **Expected content**：事件来源 + 可判断的条件 + 前置状态，例如“收到尚未澄清的想法，且项目处于 Idea / Discovery 阶段”。
- **Validation**：可被第三方判断是否成立；禁止使用“需要时”“合适时”等模糊表述。

### 4.5 Objective

- **Meaning**：该流程完成后要达成的可观察结果。
- **Required**：必需。
- **Expected content**：一句话说明结果，聚焦产出而非活动清单。
- **Validation**：结果与 Evaluation 中的验收标准对应；不引入未经批准的产品需求或技术方案。

### 4.6 Input

- **Meaning**：执行所需的材料、数据或前置产物。
- **Required**：必需（可为空，但必须写明为空的原因）。
- **Expected content**：逐项列出名称、来源、必需 / 可选、可用条件；未知信息标为 Open Question，不得补造。
- **Validation**：每一项必需的 Input 都能在执行前检查是否齐备；缺失时流程进入 `Blocked`，不得凭假设继续。

### 4.7 Context

- **Meaning**：影响执行判断的背景：项目阶段、已有决策、约束来源、相关文档。
- **Required**：必需（允许填写 `None`，并说明原因）。
- **Expected content**：项目阶段、上下游 Workflow、相关决策记录与文档链接、已知边界。
- **Validation**：链接可解析；提及的决策可追溯到具体记录；“None”不得用于掩盖已知上下文。

### 4.8 Role

- **Meaning**：参与该 Workflow 的责任角色及其职责边界。
- **Required**：必需。
- **Expected content**：至少明确 Human owner 与 AI executor 的职责；可由同一人承担多个角色，但必须写清。
- **Validation**：每个执行步骤都能对应到明确角色；不得使用“相关人员”等无法指认的表述。

### 4.9 Process

- **Meaning**：从启动到产出提交的有序步骤、检查点与停止条件。
- **Required**：必需。
- **Expected content**：编号步骤；每步包含执行者、动作、产出 / 证据和进入下一步的条件；标明需要人工确认的停点。
- **Validation**：步骤顺序可执行；每个审批停点都与第 7 节边界一致；不得出现“自动完成验收”之类步骤。

### 4.10 Constraints

- **Meaning**：范围边界、禁止事项和权限限制。
- **Required**：必需。
- **Expected content**：不做什么、不得修改的文件或系统、权限级别、与 [Permission Policy](permission-policy.md) 的关系。
- **Validation**：每条约束可检查；不与 AGENTS.md 或权限策略冲突；禁止动作被显式列出。

### 4.11 Output

- **Meaning**：流程交付的可见产物。
- **Required**：必需。
- **Expected content**：产物名称、格式、预期路径或存放位置、接收对象。
- **Validation**：产物可与 Execution Log 中的提交记录对应；不得只写“完成某任务”。

### 4.12 Evaluation

- **Meaning**：验收标准、所需证据与评估者。
- **Required**：必需。
- **Expected content**：可逐项勾选的验收标准；每项对应的证据；评估者；未通过时的处理。
- **Validation**：标准可观察、可复核；最终接受必须由人工完成；AI 自检结果不能单独作为通过依据。

### 4.13 Escalation

- **Meaning**：超出当前权限或能力时如何升级。
- **Required**：必需（无升级路径时写明“停止并向人工请求决策”）。
- **Expected content**：触发条件、升级对象、升级材料、升级期间的状态处理。
- **Validation**：触发条件可识别；升级对象明确；升级过程有记录。

### 4.14 Handoff

- **Meaning**：完成或终止后把产物交给谁、交给哪个后续流程、在什么条件下交接。
- **Required**：必需。
- **Expected content**：接收方 Workflow ID 或 `End`；携带产物；交接前置条件；未满足时的处理。
- **Validation**：目标 ID 存在或明确为 End；存在人工审批要求时不得在审批前交接；无隐式交接。

### 4.15 State

- **Meaning**：当前 Workflow 实例在生命周期中的位置。
- **Required**：必需。
- **Expected content**：第 10.1 节 9 个状态之一的精确名称。
- **Validation**：取值合法；每次变化都有 Execution Log 记录；不得从 `In Progress` 直接变为 `Completed`。

### 4.16 Execution Log

- **Meaning**：按时间顺序追加的执行与状态迁移记录。
- **Required**：必需。
- **Expected content**：时间戳、执行者、动作、状态从 / 到、证据路径或引用、结果。
- **Validation**：只追加不覆写；时间顺序正确；每条状态迁移都能找到对应证据；缺失记录视为不符合规范。

## 5. Required versus Optional Fields

- **字段层面**：上述 16 个字段全部必需。实例中没有内容时，必须显式写 `None` / `Not applicable` 并给出原因，不得留空或删除字段。
- **字段内部**：`Input` 和 `Context` 可区分必需项与可选项；`Output` 可列出可选产物；可选性必须在字段内部标注。
- **模板层面**：[Workflow Template](../templates/workflow-template.md) 必须完整覆盖 16 个字段，并给出每个字段的简要说明与占位示例。
- **实现层面**：Skill 可以只实现 Workflow 的部分步骤，但不得声称实现整个 Workflow，除非覆盖全部必需字段。

## 6. Workflow Execution Principles

1. **契约先行**：未明确 Objective、Input、Evaluation 和 Constraints 前不进入 `In Progress`。
2. **事实 / 假设 / 决策分离**：不把假设写成事实，不把建议写成已批准决策。
3. **按状态执行**：只从合法状态出发，沿第 10.2 节允许的迁移推进。
4. **缺信息即停止**：必需 Input 缺失、条件模糊或触及审批边界时进入 `Blocked` 或请求人工决策，不自行补全。
5. **证据同步记录**：每一步的证据随步骤写入 Execution Log，不事后补写。
6. **范围控制**：只修改任务范围内的文件；无明确授权不修改项目产品范围、决策记录或无关文件。
7. **最小机制**：使用现有 Skill、Tool 和模板；不为执行单个 Workflow 引入工作流引擎、多智能体基础设施或外部编排平台。
8. **可交接**：产物和状态足以让另一名执行者在不依赖口头上下文的情况下继续。
9. **不自我批准**：AI 不确认人工决策、不宣布验收通过、不执行超出权限的外部动作。

## 7. Human Approval Boundaries

| 决策类型                 | 决策者                 | 必需证据                                                     | 示例                                |
| -------------------- | ------------------- | -------------------------------------------------------- | --------------------------------- |
| 问题陈述 / Idea Brief 确认 | Human               | 确认记录与确认时间                                                | CON-001 的 `Confirmed` / `Pending` |
| MVP 范围与排除项           | Human               | 决策记录（[Decision Record](../templates/decision-record.md)） | 是否纳入某功能                           |
| 架构与长期技术选型            | Human               | 选型理由与决策记录                                                | 存储方案、技术栈                          |
| 最终验收与 `Completed`    | Human               | 逐项验收结果 + 证据引用                                            | Review → Completed                |
| 对外可见动作               | Human               | 明确的本次授权                                                  | `push`、发布、部署、对外发消息                |
| 破坏性操作                | Human               | 风险说明与确认                                                  | 删除主要目录、覆盖决策记录、破坏性数据结构变更           |
| 升级事项裁决               | Human               | 升级包：问题、选项、证据、建议                                          | Escalated → In Progress           |
| AI 可自行决定             | AI（在 Constraints 内） | Execution Log 记录                                         | 步骤顺序、工具选择、格式与内部自检方式               |

AI 可提出建议，但建议本身不构成人工批准。人工批准必须可追溯到具体记录，不能由状态字段单独推断。

## 8. Evidence-Based Completion Rules

1. **证据定义**：可复核的文件路径、命令输出、测试记录、评审记录、决策记录或带时间戳的人工确认。
2. **完成条件**：`Evaluation` 中每条验收标准均有对应证据，且人工评估者明确接受；缺一不可。
3. **禁止自我声明**：AI 的“已完成 / 已通过 / 已验证”不是证据。未实际执行的测试不得声称通过。
4. **测试要求**：只有实际运行过的检查才记录为通过；失败输出也必须保留，不得删除后重跑直至通过。
5. **证据引用**：每条证据在 Execution Log 中有路径或引用；`Evaluation` 中的勾选必须指向该证据。
6. **证据不足**：输出已生成但证据不足时状态保持 `Review`；若确认无法补齐则进入 `Blocked` 或 `Rejected`。
7. **复核**：人工可要求补充证据或驳回；驳回后必须回到 `Rejected` 并按第 10 节处理，不得直接标记完成。

## 9. Failure and Exception Handling

- **重试**：同一失败在不改变方法的前提下最多重试 2 次；需改变方法时，在日志中说明变更理由。
- **Blocked**：缺少 Input、依赖失败、工具失败或出现无法判断的歧义时进入 `Blocked`，记录阻塞点、证据、责任人、解除条件。
- **Escalated**：触及第 7 节审批边界、出现超出当前权限的风险或人工判断冲突时进入 `Escalated`，提交升级包（问题、证据、候选选项、建议）。
- **Rejected**：人工验收未通过时进入 `Rejected`，逐条记录未满足的标准；仅在人工授权返工后回到 `In Progress`。
- **Cancelled**：仅人工可取消；必须记录原因与已产生的部分产物，产物保留不删除。
- **禁止行为**：不得静默跳过失败步骤、不得伪造证据、不得删除失败记录、不得在未授权情况下改变 Workflow 范围或 ID。
- **部分产物**：失败或取消时保留可复用部分，并在 Handoff 中说明其状态为 `Partial`，不得当作已完成产物交接。

## 10. Workflow Lifecycle

### 10.1 States

| State           | 含义                                 | 进入条件（最低证据）                 |
| --------------- | ---------------------------------- | -------------------------- |
| **Not Started** | 已定义但尚未满足启动条件。                      | Workflow 文档存在，尚未执行任何步骤。    |
| **Ready**       | 必需 Input / Context 齐备，前置条件已核对，可执行。 | Input 检查记录。                |
| **In Progress** | 执行者正在按 Process 推进，证据逐步产生。          | Execution Log 中的启动记录。      |
| **Blocked**     | 因缺少输入、依赖、工具或判断而无法继续。               | 阻塞记录：原因、证据、解除条件。           |
| **Review**      | Process 已完成且 Output 已提交，等待人工验收。    | Output 清单 + 自检记录（自检不等于验收）。 |
| **Rejected**    | 人工验收未通过，需要返工或决策。                   | 逐条未满足标准与人工评审记录。            |
| **Completed**   | 人工确认全部验收标准并有完整证据。                  | 人工验收记录 + 证据引用 + 时间戳。       |
| **Escalated**   | 超出当前权限，等待人工裁决或授权。                  | 升级包（问题、证据、选项、建议）。          |
| **Cancelled**   | 人工终止流程，不再继续。                       | 取消原因与部分产物清单。               |

`Completed` 与 `Cancelled` 为终态。`Review` 与 `Rejected` 不得由 AI 自行进入 `Completed`。


### 10.2 Allowed Transitions

| From        | To          | Condition                      | Actor      | Required evidence |
| ----------- | ----------- | ------------------------------ | ---------- | ----------------- |
| Not Started | Ready       | 全部必需 Input / Context 齐备且前置条件成立 | AI 或 Human | Input 检查记录        |
| Not Started | Cancelled   | 人工在启动前取消                       | Human      | 取消原因              |
| Ready       | In Progress | 执行者开始第一步并写入日志                  | AI 或 Human | 启动记录              |
| Ready       | Blocked     | 启动前发现必需输入失效或前置条件不成立            | AI 或 Human | 阻塞记录              |
| Ready       | Cancelled   | 人工取消                           | Human      | 取消原因              |
| In Progress | Blocked     | 缺输入、依赖失败、工具失败或出现无法判断的歧义        | AI 或 Human | 阻塞记录 + 失败证据       |
| In Progress | Review      | Process 全部步骤完成且 Output 已提交     | AI 或 Human | Output 清单 + 自检记录  |
| In Progress | Escalated   | 触及审批边界或出现超权限风险                 | AI 或 Human | 升级包               |
| In Progress | Cancelled   | 人工取消                           | Human      | 取消原因 + 部分产物       |
| Blocked     | Ready       | 阻塞解除且前置条件重新核对                  | AI 或 Human | 解除证据 + 复核记录       |
| Blocked     | In Progress | 阻塞解除且人工授权继续执行                  | Human      | 解除证据 + 授权记录       |
| Blocked     | Escalated   | 当前层级无法解除阻塞                     | AI 或 Human | 升级包               |
| Blocked     | Cancelled   | 人工决定终止                         | Human      | 取消原因              |
| Review      | Completed   | 人工逐条确认 Evaluation 标准并提供证据引用    | Human only | 验收记录 + 证据引用       |
| Review      | Rejected    | 人工判定至少一条标准未满足                  | Human only | 驳回记录（逐条）          |
| Review      | Escalated   | 评审者无权裁决或存在判断冲突                 | Human      | 升级包               |
| Review      | Cancelled   | 人工终止                           | Human      | 取消原因 + 部分产物       |
| Rejected    | In Progress | 人工授权返工并给出修订计划                  | Human      | 驳回记录 + 修订计划       |
| Rejected    | Escalated   | 返工方向需更高层级决策                    | Human      | 升级包               |
| Rejected    | Cancelled   | 人工决定终止                         | Human      | 取消原因              |
| Escalated   | In Progress | 人工裁决已给出且被采纳                    | Human      | 决策记录 + 执行授权       |
| Escalated   | Blocked     | 裁决未到且相关步骤无法继续                  | AI 或 Human | 等待记录              |
| Escalated   | Cancelled   | 人工决定终止                         | Human      | 取消原因              |

### 10.3 Forbidden Transitions

- `In Progress → Completed`、`Review → Completed` 由 AI 执行，或任何形式的 AI 自我声明完成。
- 跳过 `Review` 直接进入 `Completed`。
- `Rejected → Completed`、`Not Started → Review / Rejected / Completed / Escalated`、`Completed → *`、`Cancelled → *`。
- 无 Execution Log 记录、无对应证据的状态迁移。
- 由 AI 单方面执行 `Cancelled`，或由 AI 单方面解除需要人工授权的 `Blocked`。

### 10.4 Recording Requirements

每次状态迁移必须在 Execution Log 追加一条记录，包含：时间戳、执行者、From、To、触发条件、证据路径或引用。Workflow 文档中的 `State` 字段始终等于最后一条迁移记录的 `To` 值。

## 11. Conformance Checklist

- [x] 16 个规范字段全部存在且可校验。
- [x] Workflow ID 格式、前缀和唯一性符合第 3 节。
- [x] Mode 值为六个合法 Mode ID 之一。
- [x] Process 中的人工停点与第 7 节一致。
- [x] Evaluation 中每条标准都有证据要求。
- [x] Escalation 与 Handoff 有明确对象和条件。
- [x] State 取值合法，迁移符合第 10.2 节并有日志证据。
- [x] 未引入工作流引擎、多智能体基础设施或外部编排平台。
