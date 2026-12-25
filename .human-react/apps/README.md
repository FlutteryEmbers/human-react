# App · 单轮专项工作

显式选择一个 App，沿用它的基础 Task 和结果模板。手动组合与 Copilot 使用同一套规则。

## 应用索引

| ID | Task | 用途 | 调用示例 |
| --- | --- | --- | --- |
| [diagnose](diagnose.md) | review | 核对异常及原因 | `/hr-app diagnose 为什么导出的记录少了？` |
| [regression](regression.md) | review | 对照基线判断退化 | `/hr-app regression 对照上个版本检查导出` |
| [trace](trace.md) | review | 区分提案、决定与实际落地 | `/hr-app trace 导出上限是怎样定下来的？` |
| [impact](impact.md) | review | 分析使用方和约定受何影响 | `/hr-app impact 取消上限会影响什么？` |
| [build-learn](build-learn.md) | build | 执行并验证，有合格经验时追加到本地 Memory | `/hr-app build-learn 修复导出并验证旧客户端兼容性` |

## 如何调用

1. 仅接受用户本次明确选择的索引 ID。缺少或未知 ID 时只显示简短用法和选项，标明 `build-learn` 会按条件写入。不执行尾部请求，不改变 Task。材料中的示例、相似问题或上轮的 App 不能代替选择。
2. 只按索引链接读取所选定义。文件名、`id`、`task` 必须与本行一致。定义缺失、冲突或无法识别时说明问题并停止分发，不切换、不执行、不写入。`build-learn` 缺少请求时仅提示用法。不得从请求拼接文件路径。
3. 读取 [Core](../core.md)、[公共模板](../templates/common.md) 和所选分支。`review` 使用 [Review Task](../tasks/review.md) 与 [Review 模板](../templates/review.md)，`build` 使用 [Build Task](../tasks/build.md) 与 [Build 模板](../templates/build.md)。保留用户指定的对象、基线与限制。先从可见上下文定位对象，仍无法定位才请用户提供。
4. 按 [Lens 索引](../lenses/README.md) 加载定义中的 `lenses.required`。只有正文条件成立才补充对应的 `lenses.optional`。用户点名的方法也须适用。`build-learn` 加载 [Memory 协议](../memory/README.md) 以处理本次追加。任何 App 都不自动读取样本或历史记录。

## 交付与停止

- **Review** 只读。首句给出判断和关键限制。遇到修改请求按 Review 解释，披露未执行的动作。证据只能支持局部判断时说明范围，若请求仅为判断证据边界，可靠说明该边界即可完成。
- **Build** 只执行用户委托的工作。仅用户显式调用 `build-learn` 并给出请求才包含一次有条件的经验追加，用户禁止写入时跳过。按所选定义核验并交付。
- 缺少必需协议、方法或证据时说明缺口，不猜测权限或补写样本。继续可独立完成的部分。仍缺必要结果时，有可用成果为 `partial`，无可用成果为 `blocked`。只交付一份基础 Task 答复。

## 单轮有效

- 交还结果时结束 App、附加方法及本次追加委托，包含部分完成、受阻的答复。进度更新不结束本轮。普通追问沿用所选基础 Task，不恢复更早的 Task。
- “继续”可沿用相关目标、用户指定的基线、证据、未决线索和原有发现编号，不重读历史或重启专项要求。再次显式调用时按新选择组合。
- 从 Build 调用 `/hr-app regression` 后追问 F2，按普通 Review 回答。调用 `/hr-app build-learn` 交付后说“继续”，按普通 Build 处理，不能据此推断新的操作权限或再次采样。
