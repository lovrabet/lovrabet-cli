# Dataset Discovery Workflow

## 概述

在执行 Instant API 数据操作前，需要先找到目标数据集并了解其字段结构。

## 应用选择

应用选择统一遵循[默认应用与应用发现](../guides/app-resolution.md)：未指定目标时先查默认 AppCode（顶层 `appcode` 或 `defaultApp` 解析结果）；仅在成功查询无合理匹配、核对筛选条件且用户未限定范围后，才扩大只读发现。认证、权限或连接错误不触发跨应用重试。

`--app` / `--appcode` 只对本次命令生效。临时选择其他应用后，后续每条 `detail`、`data` 或执行命令都必须显式携带该目标；资源标识必须与发现它的 AppCode 配对，不能依靠上一条命令改变默认值。

## 命令

### api-doc list/detail — 查看运行态 API 文档

写 Personal Backend Function 或复杂数据访问说明前，先用 API 文档收敛可用接口：

```bash
lovrabet api-doc list --category dataset
lovrabet api-doc list --keyword aggregate
lovrabet api-doc detail --code dataset_data_filter
```

`api-doc` 是只读文档发现命令，不是通用 HTTP fetch；不要把它替代成任意路径调用。

### dataset list — 列出数据集

| 已知线索 | 筛选 | 核对结果 |
| --- | --- | --- |
| 目标应用内的数据集 code | `--code <datasetCode>` | 核对返回的 `code` 与输入一致。 |
| 物理表名 | `--table-name "<物理表名>"` | 前缀匹配。从候选中核对完整的 `table`，再用其他已知线索消歧。 |
| 数据集展示名称 | `--name "<名称>"` | 模糊匹配。从候选中核对 `name`，有同名时结合 `table` 或已知业务范围消歧。 |

任一已知线索即可开始查询。只在目标应用内可唯一核实 `code` 时继续操作。仍有歧义时，请用户按业务特征确认，最多展示五个候选，并在可核实时附上候选总数。

```bash
# 任务明确需要整个应用的目录时
lovrabet dataset list

# 按名称过滤（服务端模糊匹配）
lovrabet dataset list --name "订单"

# 仅按物理表名前缀过滤，无需同时提供 --name 或 --code
lovrabet dataset list --table-name crm_product

# 同时限定数据集名称和物理表名（AND）
lovrabet dataset list --name "商品" --table-name crm_product

# 按 code 精确定位，只输出定位所需的信息
lovrabet dataset list --code <datasetCode> --format compress \
  --jq '.data | {total, datasets: [.datasets[] | {code, name, table}]}'

# JSON 格式输出（AI Agent 推荐）
lovrabet dataset list --format json
```

返回字段: id, code, name, source, description, table, datasetKey, pk, **fields**

`fields` 仅提供字段名。已核实字段含义和适用性时可直接构造查询。首次选用字段时，用 `dataset detail` 核对字段定义和 `deprecated` 标记。

| Flag | 类型 | 必填 | 说明 |
|------|------|------|------|
| `--name` | string | 否 | 按数据集名称包含匹配（服务端） |
| `--table-name` | string | 否 | 透传为 `tableName`，按物理表名前缀匹配（服务端） |
| `--code` | string | 否 | 按 dataset code 精确过滤（服务端，32 位 hex） |
| `--format` | string | 否 | 输出格式：`json` / `pretty` / `compress` |

`--name`、`--table-name`、`--code` 均为可选参数：可只传任意一个，也可不传筛选参数；多个参数同时传入时按 AND 组合，不会互相覆盖。不传或传空字符串时不增加对应筛选条件。

`--table-name` 使用服务端 SQL LIKE 前缀匹配。例如 `crm_product` 也可能命中 `crm_product_detail`。`%` 和 `_` 保留 SQL LIKE 通配符含义，其中 `_` 可匹配任意单个字符。

### dataset detail — 查看数据集结构

```bash
lovrabet dataset detail --code <datasetCode>

# 首次理解业务结构时，保留完整字段定义和全部关联
lovrabet dataset detail --code <datasetCode> --format compress --jq '.data | {code, name, table, pk, description, fields, relations}'

# 仅在已确认当前业务口径、为新查询选择字段时使用
lovrabet dataset detail --code <datasetCode> --format compress --jq '.data | {code, name, table, pk, description, fields: [.fields[] | select(.deprecated != true)], relations}'
```

| Flag | 类型 | 必填 | 说明 |
|------|------|------|------|
| `--code` | string | **是** | 数据集 code（32 位 hex UUID） |
| `--format` | string | 否 | 输出格式：`json` / `pretty` / `compress` |

返回内容:
- **字段列表** — name, displayName, type, dbType, pk, required, description, options, deprecated（可选）
- **关联信息** — `relations` 直接透出接口返回的原始关联信息；结构以服务端返回为准，CLI 不做补全推断
- **操作列表** — name, method, path（getList, getOne, create, update, delete 等）
- **统计** — fieldCount, operationCount

首次理解数据集或跨表查询时，保留完整的 `relations`。逐条核对来源字段、目标数据集和目标字段。同一目标可能承担不同业务角色，不按目标去重。关联缺失时，先核对已有 SQL、BFF 或业务定义，不凭字段名猜测连接条件。

跨表统计前核对关联基数和连接键的唯一性。若同一笔业务能匹配多条明细，先按统计粒度汇总或去重，再核对连接前后的业务笔数和金额。无法确认时不下汇总结论。

新查询和统计默认避开 `deprecated: true` 的字段。`deprecated` 缺失或为 `null` 时状态未知，保留候选，不能当作 `false`。

首次理解结构、复核历史数据或已有 SQL/BFF、核对用户指定字段时，使用完整字段定义。筛选后若找不到关联所需字段，复用或回读对应数据集的完整字段定义。先核实业务口径和字段是否可用，不凭筛选结果断言字段不存在，也不凭名称猜测替代字段。

详情只读取 V2 的 `fields`，排除已删除字段。若 V2 未提供字段定义，CLI 会尝试从 `dataset list` 补充字段名。仅凭字段名不能判断类型、必填或 `deprecated` 状态。涉及校验或格式时，同时核对 `data.validateRules` 和 `data.formatRules`。

### dataset sdk-doc — 查看 SDK 使用文档

```bash
lovrabet dataset sdk-doc --code <datasetCode>
```

`dataset sdk-doc` 只接受 32 位数据集 code，不接受数字 ID。返回为空时，CLI 会给出稳定的空文档提示。

## 典型工作流

```bash
# 0. 仅当满足上述扩大只读发现的条件时，查看应用目录
lovrabet app list

# 1. 在候选 app 中搜索数据集
lovrabet dataset list --app crm --name "公司"

# 2. 命中后在同一应用查看字段结构
lovrabet dataset detail --app crm --code 2874b19935c240659e8872e9e2416ae3

# 3. 确认字段名后，在同一应用执行 Instant API 数据操作
lovrabet data filter --app crm --code 2874b19935c240659e8872e9e2416ae3 \
  --params '{"where":{"name":{"$contain":"test"}},"currentPage":1,"pageSize":20}'
```

如果使用配置中的默认应用，则直接：

```bash
# 1. 搜索数据集
lovrabet dataset list --name "公司"

# 2. 首次选用字段时核对定义和 deprecated 标记
lovrabet dataset detail --code 2874b19935c240659e8872e9e2416ae3

# 3. 确认字段名后，开始 Instant API 数据操作
lovrabet data filter --code 2874b19935c240659e8872e9e2416ae3 \
  --params '{"where":{"name":{"$contain":"test"}},"currentPage":1,"pageSize":20}'
```

## 注意事项

1. 使用 `--format json` 获取结构化输出，便于程序解析
2. 数据集的 code 是 32 位 hex UUID，是所有 `data *` 命令的必填参数
3. 已明确目标但它不是配置中的默认应用时，在每条命令中显式指定 `--appcode` 或 `--app`
4. 编写 Personal Backend Function 或其他数据访问代码前，除非用户已经提供明确数据，否则先用 `api-doc`、`dataset detail`、`dataset sdk-doc` 和只读 `data` 命令确认真实结构
