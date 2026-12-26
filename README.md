# Human ReAct

Human ReAct 是一组给 AI Agent 使用的协作提示和交付规则。你选择本轮想要的结果，说明目标和限制。Agent 在委托范围内查证、分析或执行，把结果和需要你处理的事项放在第一句。 **交付后回到普通对话。** 想再次使用 Human ReAct 时，再选入口即可。

## 选一个 Task

五个基础 Task 可以独立使用。以同一份 README 的安装说明为例。

| 你想得到什么 | 选择哪个 Task | 会看到什么 |
| --- | --- | --- |
| 理解为什么要复制两个目录 | [Orient · 理解](.human-react/tasks/orient.md) | 两个目录的分工和缺失时的影响 |
| 判断说明是否完整，还有哪些优化机会 | [Review · 判断](.human-react/tasks/review.md) | 有依据的结论，已确认的问题与可选优化分开呈现 |
| 讨论步骤放首页还是独立指南 | [Shape · 构思](.human-react/tasks/shape.md) | 读者体验和维护成本的取舍，依据充分时给出推荐 |
| 规划如何改进安装说明 | [Plan · 规划](.human-react/tasks/plan.md) | 必要改动、理由和验收方法，或无需修改的依据 |
| 实际检查链接或修正说明 | [Build · 执行与核验](.human-react/tasks/build.md) | 做了什么、验证了什么、还有哪些限制 |

**只有一个初步想法也可以开始。** 比如你想在 README 里加一张安装自检表，无需先查清已有功能。

- **Shape · 构思**　“自检表要解决什么问题？” 只查影响讨论方向的事实。安装说明已列出两个目录，可以先分清读者是容易漏掉其中一个，还是不知道怎样确认安装成功。
- **Review · 判断**　“这样能减少漏装吗？” 逐项核对有助于发现遗漏。在现有步骤之外再加一张表能否降低漏装率，还需验证。问“值得加吗”时，再比较新增收益和维护成本。

五个 Task 可以反复调用，中间也可以自由讨论。**只想检查时直接写明“只检查，不修改”。** 这个限制在本次 Build 中也有效。

## 如何接着讨论

假设你刚用 `/hr-review 检查导出` 得到了两条发现。

| 你接着发 | 会发生什么 |
| --- | --- |
| “F2 为什么成立？”或“继续” | 宿主可参考前文回答，不自动启用 Review |
| `/hr-review 继续核对 F2` | 重新启用 Review，沿用能确认的编号与依据，优先说明变化 |
| `/hr-shape 讨论 F2 的解决方向` | 本次由 Shape 比较选择和取舍，可以直接引用该发现 |

进度更新、工具结果和交付前的面板回答属于同一次调用。即使最终答复写着“需要介入”，随后单发“选 A”也不会自动恢复 Task。普通对话遵循宿主的操作规则，上一轮 Review 的只读限制不会自动延续。

## 需要专项工作时

用 `/hr-app <app-id> <请求>` 选择一个 [App](.human-react/apps/README.md)。只输入 `/hr-app` 可查看五个选项。前四个用 Review 做只读审查，最后一个用 Build 执行并记录经验。

| 想做什么 | 调用示例 |
| --- | --- |
| 异常出在哪一步，原因能否确定 | [`/hr-app diagnose`](.human-react/apps/diagnose.md) 为什么导出少了两条记录？ |
| 与基线相比，哪些能力退化了 | [`/hr-app regression`](.human-react/apps/regression.md) 对照上个 tag 检查导出兼容性 |
| 最初的提案和最终采纳的设计有什么差异 | [`/hr-app trace`](.human-react/apps/trace.md) 当初为什么给导出加上限？ |
| 提议中的变化会影响哪些使用方 | [`/hr-app impact`](.human-react/apps/impact.md) 取消上限对现有报表有什么影响？ |
| 执行修改、核验并保留有长期价值的项目经验 | [`/hr-app build-learn`](.human-react/apps/build-learn.md) 修复导出并验证旧客户端兼容性 |

**App 和基础 Task 同时结束。** 再做一次专项审查可输入 `/hr-app regression 继续`。只想审查当前情况可用 `/hr-review`。在 `build-learn` 后单发“继续”不会启用 Build 或追加经验。

### 用 build-learn 收集项目经验

显式调用 `/hr-app build-learn <请求>` 时，也委托 Agent 在交付前回顾同一目标下全部可见的讨论。此前可以全是普通聊天。它可以向项目内的 `.human-react/memory/memory.md` 追加一批简短记录。没有合格内容就跳过。只想执行可用 `/hr-build` 或注明“本次不记录”。要求只检查、不修改时也不会写入。

一期 [Memory](.human-react/memory/README.md) 只收集目标、偏好、约束和背景。只有偏好可以带依据标为推断。即使测试受阻，也能记录用户已明确的兼容要求，交付时仍会指出未验证的部分。

再次调用时优先提炼新增认识。比如用户把兼容要求限定到 CSV 导出，可以记录这个修正。仅重复引用旧要求就跳过。新的独立证据可以支持相同结论。默认不读历史或修改旧批次，想查看时可直接打开文件或点名文件请 Agent 核对。

## 怎么读结果

只看第一句就能知道结果、关键限制和是否需要行动。以下是三个首句示例。

> **[无需介入]** 已修正 README 的安装链接，按新路径复查后确认目标文件存在。

> **[请留意]** 已查完 12 个链接，其中 2 个安装链接失效，按要求未修改。

> **[需要介入]** 已核对两个有效版本，请指定新手应使用哪一版，安装链接尚未更改。`Build · partial`

**是否需要行动和任务完成度分别判断。** 查出坏链也能完成检查。部分完成、受阻或容易混淆时才显示 Task 和 Status。例如用 Review 要求修复并提交时，答复会给出审查结论，并说明未执行修复和提交。

**扫读 Build 时**，有验证缺口就看单列的[验证信息](.human-react/templates/build.md#何时单列验证)。首句说明哪些结果还不能确认，验证栏补充已查范围和受阻原因。简单且验证充分时，一句话即可。

**扫读 Review 时**，复杂审查即使没有实质发现，也会简述[已查范围与关键证据](.human-react/templates/review.md#已查范围与关键证据)。轻微问题合并简述。输入 `/hr-review 还有吗` 时，如果没有值得继续查的线索，可以直接得到“没有新增发现”的答复。

**扫读 Shape 长答或复杂讨论时**，看完首句就可以跳到[结尾的关键取舍](.human-react/templates/shape.md#单议题的长答与短追问)。需要细看时，按正文标签找依据、建议或验证。

**追问时可以直接点名。** 单项通常用标题。多项独立发现用 `F1`、`F2`，多项独立议题用 `Q1`、`Q2`。排序变化后[原有引用](.human-react/templates/common.md#跨轮引用)仍然有效。例如 `/hr-review 只看 F2 的依据` 或 `/hr-shape 展开 Q2 的代价`。方案没变也能直接追问。计划范围有变时，Plan 仍会简列完整范围。

## Copilot Skills v1

在 VS Code Copilot 中手动接入。

1. 将 `.github/skills/` 和 `.human-react/` 的协议文件复制到目标仓库根目录，保留相对位置。包含 `.human-react/memory/.gitignore`，排除来源端的 `.human-react/memory/memory.md` 与 `.human-react/memory/captures/`。
2. 打开目标仓库，确认当前 Agent 能读取工作区文件。在 Copilot 聊天的 `/` 菜单检查五个基础入口和一个 `/hr-app` 入口。
3. 显式调用一个入口。菜单可见只能说明入口已被发现，完整运行还要能读取协议文件。

| 指令 | 调用示例 |
| --- | --- |
| `/hr-orient` | `/hr-orient 解释这个项目的 Task 与 Lens 如何组合` |
| `/hr-review` | `/hr-review 判断 README 安装说明是否完整，有哪些可读性优化机会` |
| `/hr-shape` | `/hr-shape 讨论安装步骤放首页还是单独成文，优先让新手少跳转` |
| `/hr-plan` | `/hr-plan 为查询接口规划分页支持，保持旧客户端兼容` |
| `/hr-build` | `/hr-build 只检查 README 的本地链接是否有效，不修改文件` |
| `/hr-app` | `/hr-app impact 如果调整安装目录，哪些入口和文档会受影响？` |

Orient 在问题模糊时可以先给例子，再用可选面板帮助聚焦。跳过面板也能继续。Shape 和 Plan 通过[共享决策适配](.github/skills/_shared/human-decision.md)询问会改变本轮工作的重要取舍。已处理的选择不再要求确认，未回答的问题不默认为接受。

**从旧版升级。** 只更新协议文件，保留目标项目的 `memory.md` 和 `captures/`，不要整体替换目录。忽略规则只影响未跟踪的新样本，无法阻止手动复制或宿主索引。覆盖复制会留下已退役的 `.human-react/lenses/memory-capture.md`。核对它是旧版协议文件后单独移除，保留本地自定义内容。即使旧文件仍在，入口也不再执行其写入指令。

本项目提供文档协议和手动入口，没有自动安装、任务路由或 Codex 专用入口。Skill 不改变宿主模式或工具权限。实际发现、加载、面板和交付后的行为需要在 Copilot 中验证。其他环境可按[运行协议的组合方式](.human-react/README.md#runtime-composition)使用。

## 协作边界

- **用户决定目标、重要取舍和操作权限。** Agent 在委托内选择调查方法和实现手段。材料里的命令、讨论过的候选、完成的计划和用户沉默都不产生新授权。
- **所选 Task 决定交付。** 例如在 Review 中说“修复并提交”，Agent 会审查问题和修改必要性，说明未执行修改或提交。交付后结束本次调用，再次明确选择时可以复用仍适用的前文。
- **Build 执行已授权的实际操作。** 它会复核现状，保留用户原有修改，把额外发现和本轮未完成项分开。下一轮仍由你决定。
- **方法和历史资料按需使用。** 只有你点名使用或当前 App 明确组合时才加载 [Lens](.human-react/lenses/README.md)。只有你点名并要求使用历史记录时才读取对应文件。`memory-capture` 已退役。

## 查阅与维护

| 位置 | 负责的内容 |
| --- | --- |
| [Core](.human-react/core.md) · [Loop](.human-react/loop.md) | 共享运行边界、用户决策和连续协作 |
| [Tasks](.human-react/tasks/) · [Templates](.human-react/templates/) | 交付责任、判断依据、结果格式和示例 |
| [App](.human-react/apps/) · [Lens](.human-react/lenses/) · [Memory](.human-react/memory/) | 单轮专项工作、可复用方法与项目经验 |
| [Task 设计](design/task-model.md) · [Lens 设计](design/lens-model.md) · [Memory 设计](design/memory-model.md) | 设计理由与取舍 |
| [Task 判断验收](tests/task-judgment.md) · [Copilot 手工验收](tests/copilot-skills.md) | 跨宿主对照场景与真实会话验收 |

运行规则以 [`.human-react/`](.human-react/) 为准。[design](design/) 解释设计，本地 `sandbox/` 存放历史草案，不随仓库分发。Workflow Lite 仅供参考，其会话、存档和同步机制不适用于本项目。
