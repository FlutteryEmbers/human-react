# Human ReAct Tasks

五个 Task 按用户本轮想获得的结果划分。选择一个入口就可以开始，续轮沿用选择。任务内的分析方法由 Agent 在委托范围内决定。

共享运行语义见 [`../core.md`](../core.md)，task 之间的关系见 [`../loop.md`](../loop.md)，输出格式见 [`../templates/`](../templates/)。

## Result-oriented Taxonomy

```text
Orient changes Human understanding.
Review establishes evidence-backed judgment.
Shape constructs a Decision Space.
Plan forms a Required Delta and Execution Model when needed.
Build changes or confirms Reality and returns verified feedback.
```

| Human 当前需要的结果 | Task | State Transition |
| --- | --- | --- |
| 理解背景、结构、机制或不同视角 | [`orient`](orient.md) | Subject + Learning Need + Available Context → Scoped Explanatory Model |
| 判断观点成立的条件，审查现状、差距、原因、适用性或优化机会 | [`review`](review.md) | Existing Target or Claim → Grounded Judgment |
| 澄清问题、发展想法或比较方向与取舍 | [`shape`](shape.md) | Human Expression + System Context + Agent Modeling Contribution → Decision Space |
| 判断必要修改并形成可执行方案 | [`plan`](plan.md) | Decision Space + Evidence + Delegation + Current State → Required Delta + Execution Model when needed |
| 确认或改变现实并验证结果 | [`build`](build.md) | Requested Outcome + Current Reality + Authorized Change → Verified Reality + Actual Change when required + Loop Closure Observation |

只在所选 Task 的边界内进行支持交付的辅助分析。用户可以跳过或重复任意 Task。建议、分析和任务选择都不增加操作权限。

以下示例展示所选 Task 如何影响对同一句请求的理解。只有用户可以切换 Task。

| Selected Task + Prompt | Task-scoped Request |
| --- | --- |
| Orient + 评价这个设计好不好 | 解释相关机制、条件、设计理由与取舍，披露评价诉求的改写 |
| Review + 修复并提交 | 审查问题、修改必要性、影响和改善方向，披露未修改、未提交 |
| Review + 理解并评价 | 一份 Review 同时包含理解模型与评价 |
| Shape + 直接实现方案 A | 围绕 A 构造、检验和比较候选方向，披露未实施 |
| Plan + 修好这个问题 | 必要修改面、执行方案和验证要求，披露尚未实施 |
| Build + 仅检查目标是否成立，不修改 | 验证当前现实并交付，不制造变更 |

## Task Prompt Contract

以下结构供维护 Task 定义使用，最终答复按[公共模板](../templates/common.md)与各自模板组织。

```markdown
# Task: <name>

> <state transformation>

## Shared Contract

## Responsibility

## Working Policy

## Boundaries

## Handback

## Complete When

## Result Projection
```

- `Shared Contract`：保证单个 prompt 可以脱离 loader 独立使用；
- `Responsibility`：定义所选 task 的主要结果责任与动作诉求的解释方向；
- `Working Policy` 说明如何判断结果可靠、哪些调查或选择可以自主完成。
- `Boundaries`：不可越过的红线；
- `Handback`：对象、证据、重要选择或权限等真实阻碍要求返回 Human 的条件，不按措辞冲突触发；
- `Complete When`：结果、证据和边界的内部核对；
- `Result Projection`：链接对应 chat projection，不复制格式规则。

Working Policy 是 task-specific 行为的唯一详细定义。Boundaries、Handback 和 Complete When 不应反向复述完整过程。Task prompt 可以简短重述当前 task 所需的共享原则，但不得建立与 [`core.md`](../core.md) 平行的定义。

## Shared Runtime Boundary

所有 task 都遵循以下最小边界：

- 所选 task 决定意图解释与主要结果责任，prompt 提供对象、关注目标、具体约束和上下文；
- 保持所选 task，将冲突措辞解释为 task 内请求并直接完成，不因措辞冲突确认、切换或降低状态；
- 实质改写按公共 Request Interpretation 披露，不冒充 Human Decision 或实际动作；
- Agent 只进行当前 task 明确允许、且服务于主要结果的局部 micro ReAct，不从公共协议、Task 选择或改写取得额外能力或操作授权；
- Agent 不改变目标、不显著扩大 scope，也不替 Human 作出重要取舍；
- material reconciliation 对 Human 可见；
- 触及目标、scope、权限或重要风险边界时 Handback；
- task 完成后不自动进入下一 task。

详细共享原则只在 [Human ReAct Core](../core.md) 定义：

- [Task-scoped Request Interpretation](../core.md#task-scoped-request-interpretation)；
- [Epistemic Separation](../core.md#epistemic-separation)；
- [Bounded Reconciliation](../core.md#bounded-reconciliation)；
- [Commitment Grounding](../core.md#commitment-grounding)；
- [Delta Grounding](../core.md#delta-grounding)；
- [Observable Boundary Gate](../core.md#observable-boundary-gate)；
- [Compatibility by Exception](../core.md#compatibility-by-exception)；
- [Task Closure and Handback](../core.md#task-closure-and-handback)。

## Optional Lens Composition

Human 可以为当前 task 显式附加一个适用的 [Lens](../lenses/)。组合遵循 `Task Contract + Human-selected Lens + resolved direct dependencies → specialized micro ReAct`：普通 Lens 只补充关注角度、证据期待或项目坐标系；带 `effects` 的 Lens 由 Human 显式选择后，只获得 metadata 声明的 protocol-owned sidecar authorization。结果仍按当前 task 的 template 投影，Lens 不增加 task scope、Status 或路由。未显式提供 Lens 时，五个 task 的行为、输出和工具自治保持不变。

## Task Index

### Orient

直接解释当前困惑。必要时只读核对与解释有关的事实，焦点模糊时先举例，续轮只补充被追问部分。见 [Orient](orient.md)。

### Review

独立审查原主张或已有产物。先给判断和关键条件，依据紧随其后。用户关心优化或是否值得尝试时，分开说明已知差距和可能收益。见 [Review](review.md)。

### Shape

先说有依据、可修正的理解，按需展开影响方向的分歧。可以只澄清问题。开放讨论中依据充分时主动推荐并说明代价，保留用户对重要取舍的决定权。见 [Shape](shape.md)。

### Plan

对照目标与现状，说明必要改动和验收依据，委托内的技术选择自主确定。修改范围变化时先说变化，再简列完整范围。见 [Plan](plan.md)。

### Build

在授权内核验或修改，遵守只检查等限制。简单结果合并验证依据，复杂结果独立展示验证。见 [Build](build.md)。

## Selection And Handback

Human 选择 task 表达本轮意图，Agent 不从 prompt 动词重新猜测 task。即使措辞明确冲突，也先保留对象、关注目标和具体约束，将诉求解释为所选 task 可承担的工作并完成，在结果中披露重要改写与处理边界。续轮保持选择，只有 Human 明确重新选择才改变。

Task 与措辞冲突不是 Handback 条件；对象无法确定、关键 evidence 缺失、重要选择未决或 task 内必要权限不足时，保留有用且可安全完成的部分并披露真实阻碍。不能借改写取消操作限制、扩大 scope、创造事实或用泛泛输出代替具体问题。

Task 可以建议少量有信息价值的可能方向，但不能自动路由、调用下一 task 或把建议变成授权。`complete / partial / blocked` 按解释后的 task 内请求判断；未执行的原文动作被转为讨论对象时不单独降低状态，也不自动成为待办或下一轮任务。状态不评价整个项目或下一 task readiness。
