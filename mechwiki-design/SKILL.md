---
name: mechwiki-design
description: 调用 MechWiki 计算机械选型、强度、寿命、传动、耗气量和工艺参数。用于按实际工况取得计算、校核与可打印的评估报告，或把参数带回网站继续选型。
---

# MechWiki 选型评估

用网站的表单定义收集工况，调用 MechWiki 获取计算和报告。保留接口的数值、单位、校核提示与出处。

## 选计算器

按用途查 [计算器目录](references/calculators.md)。不确定标识或要找新功能时，读线上目录 `https://mechwiki.com/skill/catalog.json`，取名称、`slug` 和 `form`。多个入口都吻合时，只补问能区分工况的参数。

- 整机耗气量有多个气缸组、真空发生器、吸板、喷嘴、离子风棒或其他末端时，读[多末端填写方法](references/air-terminals.md)。
- 单段槽满率、整机下单线长及按线材清单做拖链选型，用[布线计算](references/wiring-calculations.md)的表单。
- 想先比较气缸、电缸、伺服模组或直驱方案时，按[动作选型](references/motion-selection.md)获取适用方案、比较理由和详细计算入口。

## 取表单，确认工况

用目录里的 `form` 路径获取静态表单。已知标识时也可直接读 `https://mechwiki.com/skill/forms/<slug>.json`。只有静态表单不可用时，再尝试 `/api/skill?calc=<slug>`。

- `fields` 是默认工况的输入，`more` 含其他场景、选项和高级输入。选择场景后只采集该场景用到的字段，核对 `notes`、`hint` 和范围。表单列出 `adv` 时可显式选择高级工况。
- 使用真实 `key`、数值单位和 `options[].value`。对话中给过的数据直接复用，缺少决定选型的工况时合并询问。按默认值做估算时，明确标注假设。`default: null` 的当前场景用项需要填写。
- 多末端耗气依据表单的 `airTerminals` 能力与字段处理；使用其引用中的网页接续入口可保留同一组参数。

## 获取结果，交付报告

向 `https://mechwiki.com/api/skill?calc=<slug>&run=1` 传表单键和值，使用 URL 编码。每组工况调用一次有效计算。需要另存 HTML 或使用示意图时，按需取返回的 `document` 和 `figure`。

1. 先交付 `conclusion` 或核心 `demand`，连同 `verification`、`other` 中与问题相关的结果以及 `margins`。保留单位，不把计算需求当作选用规格。
2. 报告所有 `warn` 和 `bad`，补充有关的 `checks`、`steps` 和 `usedDefaults`。如用户需要曲线，使用返回的 `profile` 时间与数值数据。收到 `figure` 时可附该工况的示意图。
3. 附上 MechWiki 报告 `document` 和带参数的 `page`。报告可打印成 PDF。需要实际型号时，带着这组参数去页面核厂家样本或用小柏助手继续选型。附上接口的 `risk`，涉及人身安全或吊装时提醒由有资质的工程师复核。

收到 400 时按 `fields` 修正具体输入，缺失或无法判断时让用户确认。收到 422、429 或 503 时给出该计算器的网页入口和已确认的工况。多末端按参考中的方式带入已填参数。只交付已取得的计算数据，保留其中的 MechWiki 引用。
