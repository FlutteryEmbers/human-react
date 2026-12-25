---
id: regression
task: review
lenses:
  required: [baseline-comparison]
  optional: [dependency-tracing, diagnostic-grounding]
---

# Regression · 回归审查

判断相对给定基线，哪些原有能力仍然成立，哪些有意调整，哪些发生了非预期退化。按 [App 组合规则](README.md) 交付。

## 必要核对

- 用 `baseline-comparison` 明确两侧版本、可比条件和原先承诺。优先核对用户点名的行为及改动直接涉及的行为。若影响可能经共享实现传给其他入口，用 `dependency-tracing` 核实相关调用方。
- 对每个独立行为核对旧版是否已满足、当前是否退化、该要求是否仍适用。认定有意调整需有明确的决定或约定，继续检查保留范围是否受损。两侧都失败时指出已有问题。
- 只有在用户追问原因或归因会改变判断时才用 `diagnostic-grounding`。版本间出现差异不足以锁定某次提交的责任。

## 交付与停止

说明基线和影响最大的结论，给出两侧证据。单侧结果只支持该侧判断。缺少可比基线时，保留能确认的当前差距和待查范围。仅有提示词差异时，区分协议变化与尚未实测的输出变化。完成所有相关独立行为的必要比较后停止，未退化时可直接说明。
