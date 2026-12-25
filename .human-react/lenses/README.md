# Lens · 可复用的工作方法

Lens 说明如何核对问题、哪些证据足以支持判断，以及方法的适用边界。Task 定义交付结果和操作边界。[App](../apps/README.md) 规定具体场景下要核对的内容。

## 方法索引

| 方法 | 用途 |
| --- | --- |
| [diagnostic-grounding](diagnostic-grounding.md) | 检验异常与候选原因之间的机制 |
| [separated-analysis](separated-analysis.md) | 拆分混在一起的观察、转述、推断和假设 |
| [poc](poc.md) | 依据明确的演示目标判断本次交付取舍 |
| [baseline-comparison](baseline-comparison.md) | 核对版本、输入和预期，比较相同条件下的结果 |
| [dependency-tracing](dependency-tracing.md) | 沿实际依赖追踪行为变化及影响范围 |
| [reflection](reflection.md) | Build 交付前从相关轮次筛选项目经验，方法本身不读写记录 |

## 组合

由调用方按 [Core](../core.md#方法与上下文) 确定本轮要用的方法。普通 Task 不用预读本目录。App 使用其声明的必需方法，按条件读取可选方法。用户也可直接点名要求使用某个方法。合并相同请求，每个方法只应用一次。

1. 先排除已退役的方法。按 ID 或用户明确指定的文件定位方法，核对文件名、`id`、`applies_to` 与实际适用条件。任务不匹配时不应用。用户明确要求的方法无法使用时说明原因及对结论的影响。
2. 只读取所选方法及适用的直接依赖。方法之间不递归加载。缺少必需的能力时说明限制，不自行安装或扩大权限。
3. 方法只补充本轮工作，结果沿用当前 Task 的模板。缺少关键依赖时保留能独立成立的判断，标明限制。无关的可选依赖缺失不影响完成度。

`memory-capture` 已退役。遇到旧调用时说明退役情况，跳过残留文件并继续主任务，不触发写入或额外的完成度要求。新样本的追加及历史记录的点名读取遵循 [Memory 协议](../memory/README.md)。

## 编写方法

每个方法是一个 `<id>.md` 文件。文件头只要求与文件名一致的唯一 `id`（小写，单词间用短横线）和兼容的基础 Task 列表 `applies_to`。正文说明用途、方法、证据与局限，保留方法特有的停止条件。项目专用方法写清适用范围、版本和失效信号。

```yaml
---
id: diagnostic-grounding
applies_to: [review]
---
```

仅在有实际依赖时附加以下字段。调用方负责读取或核实，声明本身不会安装工具、执行命令或授予写入权限。

- `skills.required` 和 `skills.optional` 列出必要或按需参考的 Skill。
- `tools.required` 和 `tools.preferred` 说明需要或优先使用的能力。Task 仍可使用其他已获授权的工具。
- `references` 列出相对本目录、在允许读取范围内的参考文档。
