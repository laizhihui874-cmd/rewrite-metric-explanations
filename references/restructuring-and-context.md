# Restructuring and context guide

Read this guide when the user asks to improve a dashboard, report, chart, table, metric explanation, legend, or status rule and the issue may be larger than one sentence.

## Decide whether wording is enough

Use a wording-only change when the user can already see the metric, scope, comparison, and reading rule in the right place, but the language is unclear.

Recommend a structural adjustment when one nearby addition would remove repeated confusion. Typical examples are a visible scope note, a chart legend, a grouped field label, a threshold table, or a separate detail layer.

Recommend restructuring when users must reconstruct the meaning by searching across the page, comparing several pages, or remembering an invisible rule. Do not turn this situation into a very long tooltip.

## Make a restructuring proposal concrete

Describe the proposal in this order:

1. **User obstacle:** what the user cannot currently decide or verify.
2. **Target reading path:** what they should understand first, next, and last.
3. **Smallest useful structure:** which information belongs in the title, visible note, chart legend, tooltip, detail layer, or source record.
4. **Preserved content:** which existing field names, confirmed rules, or visual elements stay unchanged.
5. **Expected benefit:** what misunderstanding, incorrect comparison, or unsupported action the new structure prevents.
6. **Authorization boundary:** present the redesign as a proposal unless the user has asked to edit the artifact.

Use a specific content layout, not a vague instruction such as “make it clearer.”

## Ask for complete enough context

Ask only for unknown facts that affect the answer. Use these groups as a checklist, not as a mandatory questionnaire.

- **User and decision:** Who reads this, what are they deciding, and what action might follow?
- **Metric and scope:** What object is measured? Which orders, channels, products, refunds, cancellations, or estimates are included or excluded?
- **Time and comparison:** What is the current period, comparison period, update cutoff, and incomplete-period treatment?
- **Display and rule:** Where does it appear? What do labels, colors, axes, positions, thresholds, and status rules mean?
- **Evidence and constraints:** Which rules are confirmed? What evidence supports the conclusion? Which field names, layout, or business rules must remain unchanged?

When several groups are missing, request them in a compact list and say that the current proposal is provisional. Do not ask for details that would not alter the wording, the structure, or the evidence boundary.

## Example of an appropriate response shape

**当前判断：建议重构。** 现在的“风险”标签没有说明对象、日期和触发条件，用户只能凭颜色猜测，补长悬停提示也无法让用户在列表中快速判断。

**修改思路与建议：** 把风险的对象和状态结论留在列表中；把触发条件和日期范围放在紧邻标题的可见说明；把完整规则放进详情层。这样用户先知道“谁有风险”，再知道“为什么被标记”。

**请补充的背景：** 请确认风险的触发阈值、是否包含未完成周期，以及红黄绿各自代表的范围。这三项会决定状态文案和展示规则，未确认前不能写成最终规则。
