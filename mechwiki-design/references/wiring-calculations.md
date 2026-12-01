# 布线计算

从 `/skill/catalog.json` 的 `tools` 找到 `wiring`，读取它的 `form`。按表单的 `schema` 准备 JSON，将整份 JSON 作为 `data` 传给 `GET /api/skill?calc=wiring&run=1`。用 `URLSearchParams` 等工具编码，路径字段中的空格与方向中的 `+` 都要保留。目录暂未列出该工具时，按工况在[布线计算网页](https://mechwiki.com/tools/wiring?utm_source=mechwiki-skill)填写。

- `mode=fill` 计算单段槽满率。填通道 `ch` 的内尺寸、各组线材 `rows` 的外径 `od`（mm）、根数 `qty`、类别 `zone`。有分隔板时按实际宽度填写 `ch.parts`。管道用内径 `d`。总槽满率和分区槽满率都要看，截面排布可用返回的网页打开核对。
- `mode=route` 计算整机线长。按编号填写每段的方向、长度与截面。在 `runs[].path` 按走线顺序列编号，填写两端余量 `endA`、`endB`（mm）。用 `st.margin` 填采购余量比例，用 `st.round` 填向上取整的长度。结果给出每根下单长度、每段总槽和分区槽满率及采购汇总。有未定义线段或实际长度待确认时，补全路径再采纳采购数值。
- `mode=chain` 按 `rows` 的线材清单做拖链选型。按表单选择 `chain.scene`、行程 `S`、固定端偏移 `dM` 和节距 `T`（mm）。尽量填写实际线重 `q` 和拖链每米自重 `qc`（kg/m）。候选结果提供原厂样本页。选具体系列后按原厂允许的弯曲半径、内宽、架空或滑行条件复核。

60 × 40 mm 线槽，四根 Φ10 与两根 Φ8 的总槽满率为 17.3%。两段路径 1200 + 800 mm、两端各留 100 和 200 mm，采购余量 10%、按 100 mm 取整时，每根建议 2.6 m。实际报告样例见 `samples/channel-fill.html`、`samples/machine-wiring.html` 与 `samples/carrier-sizing.html`。

用返回的 `page` 打开相应页签和已填方案，按需提供 `document`。表单的 `formats` 包含 `svg` 时，可从结果的 `figure` 取得截面、整机走线或拖链安装示意。HTML 报告内已附相同图示。收到字段错误时修正对应用项。收到 422、429 或 503 时如果有 `page`，保留链接和原工况。
