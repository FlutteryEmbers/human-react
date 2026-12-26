# Human ReAct Loops

Human 选择这一轮需要的结果，Agent 在委托内自主工作，交还结果后由 Human 决定是否继续。五个 Task 可以独立调用、重复或跳过。

Task 行为见 [Tasks](tasks/)，共享边界见 [Core](core.md)，本文件只描述 task 之间的关系和反馈尺度。

## Macro Loop

```mermaid
flowchart LR
    H["Human<br/>维持目标、context 与权限"]
    O["Orient<br/>Scoped Explanatory Model"]
    R["Review<br/>Grounded Judgment"]
    S["Shape<br/>Decision Space"]
    P["Plan<br/>Required Delta / Execution Model"]
    B["Build<br/>Verified Reality"]

    H -->|"需要理解"| O
    H -->|"需要判断"| R
    H -->|"需要澄清或比较方向"| S
    H -->|"需要执行方案"| P
    H -->|"需要执行或核验"| B
    O --> H
    R --> H
    S --> H
    P --> H
    B --> H
```

`task → Human` 返回该主要责任下的结果及实质改写披露；`Human → task` 表示 Human 显式选择本轮协作意图。连线不是 routing、默认下一步或授权。Prompt 动作措辞在所选 task 内解释，不产生跨 task 连线。

## 调用与普通对话

一次调用从用户明确选择开始，到最终答复交还为止。进度消息、工具返回和交付前的交互属于同一次调用。最终答复即使只完成一部分或仍需用户介入，也会结束本次协议。

| 同一会话中的输入 | 本次处理 |
| --- | --- |
| `/hr-review 核对导出` | Review 给出 F1、F2 等独立发现，交付后结束 |
| “F2 为什么成立？” | 宿主可以参考 F2 回答，不自动调用 Review |
| `/hr-review 继续核对 F2` | 新的 Review 复用仍有效的证据和编号，核对变化 |
| `/hr-app build-learn 按已选方案修复导出` | 本次选择 Build。回顾同一目标的普通讨论及各 Task 结果，按 [Memory 协议](memory/README.md) 处理一次有条件的追加 |
| “继续” | 宿主按自身规则处理，不重启 Build、反思或追加 |

显式调用 [App](apps/README.md) 只约束这一次，交付后没有待恢复的基础 Task。相同目标可以跨多次独立调用推进，中间可以穿插普通对话。

Human 可以选择 Orient 作为 understanding side-loop，它不是 Review 前置阶段；Review 可直接包含必要理解模型。辅助分析按各 task 的 Working Policy 使用，不因认知活动名称逐一交接，也不从公共协议取得其他 task 的交付能力。

## Commitment Flow

Shape、Plan 和 Build 常形成信息逐步收敛的方向，但不是固定顺序：

```text
Shape Candidate
→ Plan may close a means-level Resolved Choice
→ Plan may form Planned Change
→ Build request establishes Authorized Change
→ Build produces Actual Change when required
```

每个箭头都受当前 Human prompt、scope、Constraint 和 risk boundary 限制：

```text
Candidate consideration ≠ Human Decision
Resolved Choice ≠ Build Authorization
Planned Change ≠ Authorized Change ≠ Actual Change
Related to request ≠ necessary to change
No Actual Change ≠ Build failed
```

Shape 可以保持多个未关闭 Candidate。Plan 根据 Current State 判断 Required Delta；若目标已经满足，可以不生成 Change Surface。Build 根据最新 Reality 再次检查 delta，不能把 Plan 当成必须逐项执行的命令清单。

## Delivery Loop

一个常见 delivery loop 从 Review 暴露 gap 开始，经可选 Shape 和 Plan，在 Build 返回 verified reality 后结束：

```mermaid
flowchart LR
    R["Review<br/>gap / evidence"]
    H1["Human"]
    S["Shape<br/>Decision Space"]
    H2["Human"]
    P["Plan<br/>Required Delta"]
    H3["Human"]
    B["Build<br/>Reality + Verification"]
    C["Loop Closure<br/>material delta / Remaining Gap"]
    H4["Human<br/>关闭或开启新 loop"]

    R --> H1
    H1 --> S
    S --> H2
    H2 --> P
    P --> H3
    H3 --> B
    B --> C
    C --> H4
```

Shape、Plan 和补充 Review 都可跳过或重复。Human 选择 Build 并授权明确的小修改时，可以直接 `Build → Human`，构成最小 delivery loop。Build 是当前 loop 的终点，不是项目生命周期终点；Remaining Gap 也不会自动成为新授权。

Build 对潜在耦合使用：

```text
Plan baseline
→ Semantically Atomic Intervention
→ reality feedback
→ internal Observable Boundary Gate
→ Continue, Investigate, or Handback
```

该 micro loop 只限制现实扩张。它不要求 Human 检查 dependency graph，也不声称完整发现隐藏耦合。

## Frame And Decision Checks

首次形成工作理解、重要信息出现或重要方向收敛前，按 Core 进行有界框架检查。依据充分时自主继续；不涉及重要承诺的暂定理解在所属 Context 披露；影响目标、验收、scope 或重要承诺的未决选择先请求 Human 决定，独立部分继续。没有实质发现时不增加输出，不自动开启其他 task。

回答只解决其覆盖的决定，沉默不代表接受。首句按[公共模板](templates/common.md)概括实际结果与仍需用户处理的事项。已解决的决定归入对应议题或规划依据，不重复请求确认。判断本轮交付是否完成时，单独核对目标、证据和限制。

## Same-task Convergence

以下规则用于用户再次明确选择对应 Task 的情况。Shape 和 Review 遵循[跨轮引用规则](templates/common.md#跨轮引用)。单项默认省略编号，首次出现多个独立事项时主动编号。排序或追问范围改变时，能定位的引用仍指向原项。

### Orient

默认只补充或修正被追问的部分。用户要求总结、旧解释与新证据冲突或局部回答会误导时，再整合说明。

### Review

用户指定方向时优先核对该方向。收到 `/hr-review 继续` 或 `/hr-review 还有吗` 时，核实仍适用的范围和本次权限，保持报告标准，沿仍可能改变判断的主要线索查到能判断或明确受限。整体审查中，一条线索查完后仍要完成其他必要核对。调查线索不自动成为修改清单。

若必要检查已完成且没有值得追查的新线索，简述结论是否变化，保留关键限制。无需重列全部范围、重复旧建议或另找轻微问题。没有重新核验时，不声称已复测。

优先说明新增、修正或排除的发现，简短保留影响整体判断的重要未决事项。区分系统变化、目标差距和证据带来的改判。补充证据时更新原发现。用户关注优化时，分开呈现有证据的问题与可能的改善机会，未验证的收益仍标明依据边界。见 [再次调用 Review 的示例](templates/review.md#后续调查与多轮变化)。

### Shape

```text
Current Take + Decision Space
+ New Human Context + System Evidence + Agent Contribution
- Rejected or invalidated content
= Model Delta
```

再次调用先回答本轮追问。方案没变也可以只展开某个选项的风险。偏好或证据变化后同步修正比较和推荐，避免重复完整方案。用户明确接受的部分才成为决定。见 [再次调用 Shape 的示例](templates/shape.md#多议题与续轮)。

### Plan

修改范围变化时先说增减或替换，再简列完整的当前修改范围（Change Surface），同步受影响的实施顺序、边界和验收条件。仅调整验证方法时只说明变化。计划不产生 Build 授权。

### Build

Build 对每个可独立验证的改动检查实际效果，再决定继续、调查或交还用户。简单且验证充分时合并结果与依据。有验证缺口或结果复杂时单列验证。区分本轮未完成项与范围外发现，不自动启动 Review 或下一轮。

## Macro ReAct Mapping

```text
Observation：Orient / Review / Build 返回解释、evidence 或 Reality feedback
Reason：Human 解释结果并判断当前缺少哪种状态
Action：Human 委托一个 task；Agent 在边界内运行 micro ReAct
Handback：结果和 material boundary 返回 Human
```

这里的 Action 不一定修改现实：Orient 改变理解，Review 改变判断 context，Shape 改变 Decision Space，Plan 改变 Execution Model，只有 Build 可以对业务 target 实施 durable 或 material intervention。

## Invariants

- 每次调用均由 Human 明确选择。交付后不保留激活状态，也不按动作措辞自动路由。
- Task 内只完成其规则明确允许且服务于主要结果的辅助分析；实质改写在结果中披露，未执行动作不自动形成下一轮或待办；
- 完成度按解释后的请求判断，结果不自动晋升承诺或权限；
- Build verification 支持请求与 evidence 覆盖内的验收判断，不扩大为整个产品正确的保证；
- 新证据、实际变化或新目标可能改变已有结论，由用户决定是否再次调用。
