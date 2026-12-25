---
name: hr-app
description: 用户显式调用 /hr-app 时，按 ID 选择单轮专项审查，或用 build-learn 执行请求并按条件追加本地项目经验。
argument-hint: "<app-id> <请求>"
user-invocable: true
disable-model-invocation: true
---

# Human ReAct App

用法为 `/hr-app <app-id> <请求>`。只解析用户本次调用。保留宿主模式和工具权限。相对路径从本文件所在目录解析，链接不代表内容已加载。

1. 先读[应用索引](../../../.human-react/apps/README.md)。将第一个以空白分隔的词与 ID 精确匹配，余文原样作为请求。缺少或未知 ID 时按索引给出用法和简短选项，注明 `build-learn` 有条件写入本地 Memory。空的 `build-learn` 请求只提示用法。以上情况均不启用或恢复 Task，不执行尾部文字。
2. 仅沿索引链接读取所选定义，核对文件名、`id` 和 `task`。索引或定义缺失、无法读取或不匹配时停止分发并说明，不启用或恢复 Task，不执行或写入。不得用输入拼接路径。
3. 逐份读[共享 Core](../../../.human-react/core.md)、[公共模板](../../../.human-react/templates/common.md) 和匹配的一个分支。`review` 读 [Review Task](../../../.human-react/tasks/review.md) 和 [Review 模板](../../../.human-react/templates/review.md)。`build` 读 [Build Task](../../../.human-react/tasks/build.md) 和 [Build 模板](../../../.human-react/templates/build.md)。无需再调用其他命令。
4. 按 [Lens 索引](../../../.human-react/lenses/README.md) 读取所需方法及适用的直接依赖。用户显式调用 `build-learn` 并给出请求时，按 [Memory 协议](../../../.human-react/memory/README.md) 处理受托的单次追加，保留禁止写入等限制。只有用户点名并要求使用某份记录时才按协议读取指定文件。
5. 按索引交付一份对应 Task 的结果，缺少必要文件时说明影响。交付前的进度和澄清仍在本次调用内。最终答复一经交还，App、基础 Task、Lens、模板与本次追加委托一起结束。普通追问由宿主处理，再次显式调用时按本次选择复用相关的可见上下文。
