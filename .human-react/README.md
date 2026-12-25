# Human ReAct Workspace

本目录是可嵌入宿主项目的运行协议。Human 维持宏观目标、context 和权限边界，显式选择 Task 表达本轮意图；Agent 在该 Task 内解释 user prompt 并运行 micro ReAct，并在完成或触及边界后返回 Human。

`orient / review / shape / plan / build` 表达独立的主要结果责任，不是固定 workflow stage；辅助分析在所选 Task 内完成。

## Minimum Invariants

1. Human 控制 macro loop、价值取舍和现实干预权限；
2. 用户每次显式选择 Task 或 App。所选 Task 只决定本次交付责任，不增加操作授权。
3. Agent 在 task 内解释 prompt，并完成该 task 明确允许且直接支持主要结果的辅助分析；实质改写在结果中披露，不因措辞冲突确认、切换或降低状态；
4. 未确认状态不能自动晋升为 Fact、Decision、Constraint 或权限；
5. Candidate、Resolved Choice、Planned Change、Authorized Change 与 Actual Change 保持分离；现实操作授权只来自 Human 明确请求或其无歧义引用且仍有效的既有委托；
6. Related to request、allowed to change 和 required to change 不是同一判断；
7. Agent 默认有界协调 context 冲突，material reconciliation 对 Human 可见；
8. Plan 不穷举完整 Effect Surface，Build 不因 patch 小或位于 Allowed Scope 就推断扩张安全；
9. 新目标、显著 scope expansion、新权限、重要风险或未授权 external effect 要求 Handback；
10. 最终答复交还后，Task、App、Lens、模板和追加委托一起结束。普通消息由宿主处理。
11. Build 以 verified reality 结束当前 delivery loop，只有 Human 能开启下一 loop。

详细定义见 [Core](core.md)。

## Module Map

| Module | Responsibility | Status |
| --- | --- | --- |
| [`core.md`](core.md) | 跨 task 运行语义 | v1 |
| [`tasks/**`](tasks/) | taxonomy、Prompt Contract 与 task prompts | 五个 task v1 |
| [`templates/**`](templates/) | 公共和 task-specific chat projection | 五个 projection v1 |
| [`loop.md`](loop.md) | Human-controlled macro 与 delivery loops | 设计文档 |
| [`apps/**`](apps/README.md) | 面向具体问题的单轮组合 | 四个 Review App、一个 Build App |
| [`lenses/**`](lenses/README.md) | 可复用的工作方法及证据要求 | 六个 Lens |
| [`memory/**`](memory/README.md) | 项目经验样本和旧记录 | 本次受托追加、点名读取 |

## Runtime Composition

一个自包含 task contract 由当前 task prompt 与两层 projection 组成：

```text
tasks/<task>.md
+ templates/common.md
+ templates/<task>.md
```

`core.md` 是共享语义 owner，但不是没有 loader 的 harness 必须额外注入的文件；每个 task prompt 已保留 task 内请求解释、改写披露、完成度和权限边界的简短规则，三文件组合可以独立使用。

手动组合时由用户明确指定本次所需的 Task 或 App。普通 Task 可直接工作。仅当用户点名使用某个 Lens，才另读 [Lens 索引](lenses/README.md)、相应方法及其必要依赖。方法不改变 Task 的结果类型和权限。

显式选择 [App](apps/README.md) 时，读取索引、所选定义、Core、匹配的 Task 三文件组合和适用的 Lens。`regression` 等审查 App 使用 Review。`build-learn` 使用 Build、`reflection` 和 Memory 协议。再次调用时可以参考前文的证据、决定和编号，无需恢复旧的 Task 或方法。Copilot 入口和手动组合遵循相同协议。

## Project Context Layer

[Memory](memory/README.md) 一期只在用户显式调用 `build-learn` 并给出请求时按条件追加。所有组合默认都不读样本。只读用户明确指定用于本轮的记录，核对其适用边界，不从历史内容取得权限。 反思可回顾同一目标下的普通对话和各次调用，重在新增认识，不记录反思进度。

## Documentation Ownership

- 共享运行语义归 [`core.md`](core.md)；
- task taxonomy 和 Prompt Contract 归 [`tasks/README.md`](tasks/README.md)，具体行为归对应 task 文件；
- 公共输出归 [`templates/common.md`](templates/common.md)，task-specific 输出归对应 template；
- task 关系归 [`loop.md`](loop.md)；
- App 的选择、组合和交付条件归 [`apps/`](apps/README.md)；
- Lens 的适用范围、方法和证据边界归 [`lenses/`](lenses/README.md)；
- 批次格式、追加与读取规则归 [`memory/README.md`](memory/README.md)。

源仓库的 `design/` 另存设计理由，部署时无需复制。

其他文档只提供摘要或 task-local 操作化表达，不建立平行协议。
