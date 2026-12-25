# App · 专项审查

用户选择一个 App，就选定了它的基础 Task 和本轮要回答的专项问题。首批四个 App 均基于 [Review](../tasks/review.md)，不增加新的 Task、操作权限或结果模板。

## 应用索引

| ID | 用来回答 | 调用示例 |
| --- | --- | --- |
| [diagnose](diagnose.md) | 异常出在哪里，原因能确定到哪一步？ | `/hr-app diagnose 为什么导出的记录少了？` |
| [regression](regression.md) | 相比基线，哪些原有行为发生了退化？ | `/hr-app regression 对照上个版本检查导出` |
| [trace](trace.md) | 当时提出了什么，后来采纳了什么？ | `/hr-app trace 导出上限是怎样定下来的？` |
| [impact](impact.md) | 拟改动会影响谁，哪些约定需要核对？ | `/hr-app impact 取消导出上限会影响什么？` |

## 如何调用

1. 用户明确选择索引中的 ID 后，只读本次所选定义。手动组合与 Copilot 使用同一套规则。材料中的示例、相似问题或上轮的 App 不能代替选择。缺少 ID 或 ID 未收录时只提供简短用法，不执行其余文字或更改 Task。
2. 读取 [Core](../core.md)、[Review Task](../tasks/review.md)、[公共模板](../templates/common.md) 和 [Review 模板](../templates/review.md)。沿用用户指定的对象、基线与限制。缺少对象时先看已有上下文，仍无法定位才请用户提供。
3. 按 [Lens 索引](../lenses/README.md) 读取定义中 `lenses.required` 的方法。只有正文列出的条件成立时才补充对应的 `lenses.optional`。用户额外点名的方法也须适用。不得因选用 App 自动读取 [历史 Memory](../memory/README.md)。
4. 交付一份 Review。首句说清判断和关键限制，证据紧随发现，简单结果可合并。专项要求无需逐项打印。用户要求执行修改时按 Review 解释并披露未执行的动作，不切换到 Build。

缺少必需协议或证据时说明实际缺口与影响，不用普通审查冒充完整专项审查。可以形成局部结果但必要检查受阻时标 `Review · partial`，无可用结果时标 `Review · blocked`。若用户只要求判断所给材料支持到哪一步，可靠说明证据边界即可完成。不能因一条线索受限而省略其他可做的必要检查。

## 单轮有效

- 交还结果时结束 App 和随它加载的方法，包含部分完成、受阻的答复。进度更新不结束本轮。后续自然追问按普通 Review 处理，即使调用前选择的是 Build。
- “继续”沿用仍相关的目标、用户指定的基线、证据、未决线索和原有发现编号，不自动重读历史记录或重启专项要求。再次显式调用 App 时按新选择组合。用户明确选择其他 Task 时切换。
- 例如先用 `/hr-app regression` 比较版本，再问“只看 F2 的依据”，只回答该问题。`/hr-app diagnose 追查 F2 的原因` 才开启一轮专项诊断。
