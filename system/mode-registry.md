# Mode Registry

本注册表是六种工作方式的索引。正式定义见 `system/modes/`；Workflow 字段与状态规则见 [Workflow Specification](workflow-specification.md)；已有流程清单见 [Workflow Registry](workflow-registry.md)。

## Registry

| Mode ID | Mode | Purpose | Typical triggers | Formal definition | Example Workflow IDs |
| --- | --- | --- | --- | --- | --- |
| `MODE-CON` | Conversation | 把模糊想法和隐性假设转化为可确认的问题陈述 | 想法未澄清；目标 / 用户 / 场景需对齐；进入研究前需确认边界 | [conversation.md](modes/conversation.md) | `CON-001` |
| `MODE-RES` | Research | 收集可追溯证据，验证假设，输出结构化结论 | 已有问题陈述与假设；需验证用户问题；需对比方案 | [research.md](modes/research.md) | `RES-001` |
| `MODE-DES` | Design | 把已验证需求转化为范围、方案、决策记录和验收标准 | 需求明确但路径不清；需定义 MVP 或架构；需记录关键决策 | [design.md](modes/design.md) | `DES-001`, `DES-002` |
| `MODE-DEL` | Delegation | 把目标拆成可验收的任务契约，执行并交付 | 已有批准方案或任务契约；需明确责任与验收；需质量评审 | [delegation.md](modes/delegation.md) | `DEL-001`, `DEL-002` |
| `MODE-AUT` | Automation | 把重复、稳定、规则明确的工作固化为可复用能力 | 同类任务重复且步骤稳定；人工易遗漏；已有模板或脚本 | [automation.md](modes/automation.md) | `AUT-001` |
| `MODE-ORC` | Orchestration | 协调多个模式、角色与 Workflow，跟踪依赖、状态和风险 | 项目跨阶段；任务有依赖 / 并行；需要统一检查点 | [orchestration.md](modes/orchestration.md) | `ORC-001` |

## Naming and scope

- Mode ID 为稳定标识：`MODE-CON` / `MODE-RES` / `MODE-DES` / `MODE-DEL` / `MODE-AUT` / `MODE-ORC`。
- Workflow ID 使用前缀 `CON` / `RES` / `DES` / `DEL` / `AUT` / `ORC` 加三位序号，例如 `CON-001`。规则见 [Workflow Specification](workflow-specification.md#31-id-命名)。
- 一个 Mode 可包含多个 Workflow；一个 Workflow 可有一个或多个 Skill；一个 Skill 可使用多个 Tool。不要求一对一映射。
- 本注册表只登记工作方式和索引，不定义具体产品需求或技术方案。
