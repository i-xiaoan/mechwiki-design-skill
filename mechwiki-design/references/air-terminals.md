# 整机耗气量的多末端工况

计算标识 `cylinder-air-consumption`。先读[当前表单](https://mechwiki.com/skill/forms/cylinder-air-consumption.json)，其中 `airTerminals.kinds` 给出可用的末端类型和字段。沿用表单中的单位、默认值和取值范围。六类末端包括气缸、真空发生器、自制吸板或海绵吸盘、喷嘴吹气、气源式离子风棒、其他耗气设备。

- 顶层字段填写第一组气缸，同规格气缸数量填 `nc`。增加不同气缸组时，以 `kind=cylinder` 添加独立的末端。
- 其他末端按每台实际通气流量、流量单位、数量和供气方式采集。当前选项中 `mode=0` 使用每次通气秒数和每分钟次数，`mode=1` 持续供气，`mode=2` 按占空比。以表单 `modes` 判断哪些字段生效。真空发生器的流量参数采用厂家样本在所填供气压力下给出的压缩空气消耗量。
- 每组用自己的 `URLSearchParams` 编码，再把结果作为重复的 `end` 加到请求。按 `maxTotal` 控制总组数，`airOnly=1` 时跳过第一组气缸。错误里的 `end.1` 指第一个追加的末端。
- 平均耗气量用于估算气源需求，同时供气额外核对实际动作重叠。各组应按相同标准状态折算。

下面的示例只统计两根气源式离子风棒，每根通气时耗气 12 L/min (ANR)，占空比 50%。当前表单没有 `airTerminals` 能力时，交给网页继续，保留全部已收集的参数。

```js
const origin = "https://mechwiki.com";
const inputs = new URLSearchParams({ airOnly: "1" });
inputs.append("end", new URLSearchParams({
  kind: "ionizer", rate: "12", unit: "0", mode: "2", duty: "50", count: "2",
}).toString());

const endpoint = new URL("/api/skill", origin);
endpoint.search = new URLSearchParams({ calc: "cylinder-air-consumption", run: "1" });
for (const [key, value] of inputs) endpoint.searchParams.append(key, value);

const page = new URL("/calc/cylinder-air-consumption?utm_source=mechwiki-skill", origin);
page.hash = inputs.toString();
```

支持多末端的接口会返回汇总值、各组分项数据和能恢复这些末端的 `page`。在旧服务上使用示例的 `page`，在计算页核对各组输入和结果。
