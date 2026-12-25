---
name: hr-app
description: 用户显式调用 /hr-app 时，按所选 ID 做一轮异常诊断、回归审查、设计溯源或影响分析。
argument-hint: "<app-id> <请求>"
user-invocable: true
disable-model-invocation: true
---

# Human ReAct App

用法为 `/hr-app <app-id> <请求>`。本入口只解析用户本次调用，不推测 App、不改变宿主模式或授权。相对路径从本文件所在目录解析，链接不代表内容已加载。

1. 先读取[应用索引](../../../.human-react/apps/README.md)。无法读取时说明无法选择 App，保持原 Task 并停止分发。把命令后第一个以空白分隔的词与索引 ID 精确匹配，其余文字原样保留为请求。缺少 ID 或未命中时只给用法和索引中的简短选项，保持原 Task，不执行余下请求。不要把输入拼成文件路径。
2. 有效 ID 显式选择 Review。按索引链接读取所选 App，逐份读取[共享 Core](../../../.human-react/core.md)、[Review Task](../../../.human-react/tasks/review.md)、[公共模板](../../../.human-react/templates/common.md)和 [Review 模板](../../../.human-react/templates/review.md)。直接使用这些文件，无需再调用 `/hr-review`。
3. 按组合规则读取 [Lens 索引](../../../.human-react/lenses/README.md)、所需方法和适用的直接依赖。仅在用户点名并要求使用历史记录时，按 [Memory 协议](../../../.human-react/memory/README.md) 只读指定文件。
4. 按 App 的要求交付一份 Review。本轮交还后结束 App 和附加方法，普通追问按 Review 继续。未能读取必要文件时说明缺失和影响，不假装完成专项检查。
