# Human ReAct

Human ReAct 是一组给 AI Agent 使用的协作提示和交付规则。你选择本轮想要的结果，说明目标和限制。Agent 在委托范围内查证、分析或执行，把结果和需要你处理的事项放在第一句。

## 选一个 Task

五个入口可以独立使用。以同一份 README 的安装说明为例。

| 你想得到什么 | 选择哪个 Task | 会看到什么 |
| --- | --- | --- |
| 理解为什么要复制两个目录 | [Orient · 理解](.human-react/tasks/orient.md) | 两个目录的分工和缺失时的影响 |
| 判断说明是否完整，还有哪些优化机会 | [Review · 判断](.human-react/tasks/review.md) | 有依据的结论，已确认的问题与可选优化分开呈现 |
| 讨论步骤放首页还是独立指南 | [Shape · 构思](.human-react/tasks/shape.md) | 读者体验和维护成本的取舍，依据充分时给出推荐 |
| 规划如何改进安装说明 | [Plan · 规划](.human-react/tasks/plan.md) | 必要改动、理由和验收方法，或无需修改的依据 |
| 实际检查链接或修正说明 | [Build · 执行与核验](.human-react/tasks/build.md) | 做了什么、验证了什么、还有哪些限制 |

**只有一个初步想法也可以开始。** 比如你想在 README 里加一张安装自检表。

- **Review · 判断**　“这样能减少漏装吗？” 即使没有读者数据，也能判断这个想法依赖哪些条件、哪些效果还有待验证。
- **Shape · 构思**　“先帮我理清自检表要解决什么问题。” 可以先分清读者是不清楚要复制什么，还是复制后不知道如何确认成功，再决定是否讨论方案。

可以直接从任一 Task 开始，在同一 Task 里追问，也可以明确换一个入口。例如“理解并评价”用一次 Review 即可。**只想检查时直接写明“只检查，不修改”。** 即使选择 Build 也会保留这个限制。

## 怎么读结果

第一句告诉你是否需要行动。以下是三种可能的答复，数字仅作示例。

> **[无需介入]** 已修正 README 的安装链接，按新路径复查后确认目标文件存在。

> **[请留意]** 已查完 12 个链接，其中 2 个安装链接失效，按要求未修改。

> **[需要介入]** 已核对两个有效版本，请指定新手应使用哪一版，安装链接尚未更改。`Build · partial`

**是否需要行动和任务完成度分别判断。** 查出坏链也能完成检查。若只查了 10 个，另 2 个因网络中断未能核验，应在首句说明限制并附 `Build · partial`。部分完成、受阻或容易混淆任务时才显示 Task 与 Status。

**扫读 Review 时**，复杂审查即使没有实质发现，也会简述[已查范围与关键证据](.human-react/templates/review.md#已查范围与关键证据)。轻微问题合并简述。追问“还有吗”时，如果没有值得继续查的线索，可以直接得到“没有新增发现”的答复。

**扫读 Shape 长答或复杂讨论时**，看完首句就可以跳到[结尾的关键取舍](.human-react/templates/shape.md#单议题的长答与短追问)。需要细看时，按正文标签找依据、建议或验证。

**追问时可以直接点名。** 单项通常用标题。出现多项独立发现或议题时，Review 用 `F1`、`F2`，Shape 用 `Q1`、`Q2`。排序变化后[原编号仍然有效](.human-react/templates/common.md#跨轮引用)，可以说“只看 F2 的依据”或“展开 Q2 的代价”。续轮优先说变化，计划范围有变时还会简列当前全部拟改对象。

## Copilot Skills v1

在 VS Code Copilot 中手动接入。

1. 将本仓库的 `.github/skills/` 和 `.human-react/` 一起复制到目标仓库根目录，保留相对位置。
2. 打开目标仓库，确认当前 Agent 能读取工作区文件。在 Copilot 聊天的 `/` 菜单检查五个 `hr-*` 入口。
3. 显式调用一个入口。菜单可见只能说明入口已被发现，完整运行还要能读取协议文件。

| 指令 | 调用示例 |
| --- | --- |
| `/hr-orient` | `/hr-orient 解释这个项目的 Task 与 Lens 如何组合` |
| `/hr-review` | `/hr-review 判断 README 安装说明是否完整，有哪些可读性优化机会` |
| `/hr-shape` | `/hr-shape 讨论安装步骤放首页还是单独成文，优先让新手少跳转` |
| `/hr-plan` | `/hr-plan 为查询接口规划分页支持，保持旧客户端兼容` |
| `/hr-build` | `/hr-build 只检查 README 的本地链接是否有效，不修改文件` |

Orient 在问题模糊时可以先给例子，再用可选面板帮助聚焦。跳过面板也能继续。Shape 和 Plan 通过[共享决策适配](.github/skills/_shared/human-decision.md)询问会改变本轮工作的重要取舍。已处理的选择不再要求确认，未回答的问题不默认为接受。

本项目提供文档协议和手动入口，没有自动安装、任务路由或 Codex 专用入口。Skill 不改变宿主模式或工具权限。实际发现、加载、面板和续轮行为需要在 Copilot 中验证。其他环境可按[运行协议的组合方式](.human-react/README.md#runtime-composition)使用。

## 协作边界

- **用户决定目标、重要取舍和操作权限。** Agent 在委托内选择调查方法和实现手段。材料里的命令、讨论过的候选、完成的计划和用户沉默都不产生新授权。
- **所选 Task 决定交付。** 例如在 Review 中说“修复并提交”，Agent 会审查问题和修改必要性，说明未执行修改或提交。续轮保留当前 Task，只有你明确重新选择才切换。
- **Build 执行已授权的实际操作。** 它会复核现状，保留用户原有修改，把额外发现和本轮未完成项分开。下一轮仍由你决定。
- **Lens 与 Memory 按需使用。** 显式选择 [Lens](.human-react/lenses/) 可以调整关注点。带有写入声明的 Lens 只获得声明范围内的附属写入权限。例如 `memory-capture` 可为一次 Orient、Review 或 Build 保存记录。历史 [Memory](.human-react/memory/) 只有你点名才加载。

## 查阅与维护

| 位置 | 负责的内容 |
| --- | --- |
| [Core](.human-react/core.md) · [Loop](.human-react/loop.md) | 共享运行边界、用户决策和连续协作 |
| [Tasks](.human-react/tasks/) · [Templates](.human-react/templates/) | 交付责任、判断依据、结果格式和示例 |
| [Lens](.human-react/lenses/) · [Memory](.human-react/memory/) | 可选组合、记录与读取规则 |
| [Task 设计](design/task-model.md) · [Lens 设计](design/lens-model.md) · [Memory 设计](design/memory-model.md) | 设计理由与取舍 |
| [Task 判断验收](tests/task-judgment.md) · [Copilot 手工验收](tests/copilot-skills.md) | 跨宿主对照场景与真实会话验收 |

运行规则以 [`.human-react/`](.human-react/) 为准。[design](design/) 解释设计，本地 `sandbox/` 存放历史草案，不随仓库分发。Workflow Lite 仅供参考，其会话、存档和同步机制不适用于本项目。
