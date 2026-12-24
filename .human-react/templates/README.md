# Chat Projection Templates

这里定义用户怎样阅读一轮结果。首句回答问题并提示是否需要介入，正文用标签定位重点，证据紧邻对应判断。Task 定义交付责任与边界，模板不改变权限或自动切换 Task。

## 文件索引

| 模板 | 阅读重点 |
| --- | --- |
| [公共规则](common.md) | 首句、介入提示、完成度和必要披露 |
| [Orient](orient.md) | 解释、依据与适用边界 |
| [Review](review.md) | 判断、证据、问题与可选优化 |
| [Shape](shape.md) | 议题、候选关系、推荐和用户决定 |
| [Plan](plan.md) | 修改必要性、当前范围与验收 |
| [Build](build.md) | 实际结果、验证范围与剩余问题 |

## Composition

```text
tasks/<task>.md
+ templates/common.md
+ templates/<task>.md
→ Complete Task Contract
```

按所选 Task 搭配公共模板和一份专用模板。用户在一个 Task 内追问时沿用同一组合。

## 阅读与验收

- 先看首句。用户应能判断结果、重要限制以及自己是否需要行动。完成度单独判断，字段显示规则见 [common.md](common.md)。
- 再看正文。只在需要时展开标签、表格和证据，每项依据有一个主要位置。示例展示可能的表达，字段、标签和段落不要求全部出现。
- 追问优先回答变化。保留引用、本轮必要验证、改写说明、重要偏差和已声明的 Lens 回执。计划范围有变时简列完整范围。
- 省去空章节、工具流水账和自动下一步。没有必要修改时交代判断依据，不制造计划或改动。

共享运行语义见 [Core](../core.md)，五个 Task 的职责见 [Tasks](../tasks/)。
