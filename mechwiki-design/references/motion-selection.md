# 标准件选型

用 `/skill/catalog.json` 的 `tools` 中的 `select` 条目取得静态表单。表单中的 `actions` 列出动作、模式和默认预设。目录暂未列出该工具时，打开[标准件选型网页](https://mechwiki.com/calc/select?utm_source=mechwiki-skill)并按已确认的工况填写。

水平两端用 `action=line2`，水平多点用 `lineN`，竖直升降用 `lift`。填负载 `m`（kg）、行程 `L`（mm）、单程时间 `t`（s）和重复定位精度 `acc`（±mm）。方向 `dir` 取 0 水平或 1 竖直向上。停位 `stops` 取 0 两端、1 若干固定位置、2 任意位置。显式给出的方向和停位会覆盖动作预设。用 `usedDefaults` 标注估算采用的缺省值。

```text
GET /api/skill?calc=select&run=1&action=lift&m=50&L=480&t=1.2&acc=0.02&stops=1
```

这组工况的平均速度为 400 mm/s，峰值速度 600 mm/s，加速度约 0.15 g。保留 `options` 的顺序、判断理由、估算数值和主要零件。成本档位用于相对比较。先交付 `page` 和需要的 `document`，再按所选方案的 `options[].calc.href` 打开对应详细计算。型号、承载和余量依据后续校核与原厂参数。

旋转分度、摆动、夹持、吸取、压装、输送使用表单中对应的 `action`。结果 `kind=reference` 给出各方案的适用场景和相应详细计算入口，可在该入口填写具体工况。

收到 400 时查看 `fields`。收到 422、429 或 503 时优先使用返回的 `page`，打开后可恢复同一动作和已填参数。报告支持 HTML。
