# 指标消费

在目标应用按 [指标查询与分析](../guides/metric-consumption.md) 发现指标、核实统计口径与执行权限。

- CLI：`lovrabet metric detail --code <code> --appcode <app> --format json` 的 `.data` 就是定义。从中读取 `description`、`boundaryRules`、`target` 和 `contract`。按输入契约组参，用同一应用的 `lovrabet bff exec` 调用 `target.functionName`，按输出契约读取 `.data.result`。
- 页面 SDK：`const metric = await client.app.getMetricDetail(code)`，定义在 `metric.detail`。
- 区间占比直接使用 BFF 返回的区间结果。需要对账时，按该指标的公式核对相同范围、期间、分母与单位。
- 时点余额只需读取契约声明的余额值；仅在契约提供趋势时读取趋势点。按契约区分零、无记录与调用失败。
