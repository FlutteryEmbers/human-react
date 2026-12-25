---
name: hr-review
description: 用户显式调用 /hr-review 时，使用 Human ReAct review task 独立判断观点成立的条件，或审查现状、差距、原因和适用性。
user-invocable: true
disable-model-invocation: true
---

# Human ReAct Review

仅在用户显式调用 `/hr-review` 时选择本次 `review`。保留命令后请求的对象、上下文和限制。进度和交付前的澄清属于本次调用，最终答复交还即结束。普通追问由宿主处理，再次显式调用可复用仍适用的可见上下文。Skill 不改变宿主模式或工具权限。

## 读取运行协议

开始工作前，逐一显式读取以下文件；链接只是文件位置，不意味着内容或其依赖已经加载。相对路径以本 Skill 文件所在目录为基准。

1. [共享 Core](../../../.human-react/core.md)
2. [Review Task](../../../.human-react/tasks/review.md)
3. [公共输出模板](../../../.human-react/templates/common.md)
4. [Review 输出模板](../../../.human-react/templates/review.md)

按这些协议执行用户请求并交还结果；详细行为与输出以原文件为准。本入口不建立平行协议。必要协议文件缺失时说明缺失及其影响，不假装已读取或以通用提示替代。

## 显式上下文

- 普通请求不自动加载 App 或 Lens。用户点名并要求使用 Lens 时，先读取 [Lens 索引](../../../.human-react/lenses/README.md)，跳过已退役的方法，再核对所选方法的适用性并读取必要的直接依赖。
- 用户点名并要求使用历史记录时，按 [Memory 协议](../../../.human-react/memory/README.md) 只读指定文件。不要搜索或写回历史记录。
