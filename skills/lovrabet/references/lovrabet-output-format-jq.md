# 输出格式与全局 `--jq`

运行态 `lovrabet` 的声明式命令统一支持**结构化输出**、**compress 默认偏好**和**全局 `--jq`**。

## `--format`

| 值 | 说明 |
|----|------|
| `json` | 缩进 JSON，信封 `{ ok, command, risk, data?, ... }` |
| `compress` | 与 `json` 同一信封，**单行**紧凑，适合 Agent / 管道 |
| `pretty` | 人类可读（非 JSON 信封的展示型输出，依命令而定） |

解析顺序：**CLI `--format`** > 配置文件 `format` > 默认（产品默认多为 **compress**，以当前 CLI 版本 `--help` 为准）。

## 结构化输出契约

- `json` / `compress` 只输出机器可读信封，不携带运行时升级提示等交互式 notice。
- 升级提示只在交互式 `pretty` 输出中写入 stderr，不污染 stdout。
- 自动化脚本不要依赖 `_notice.update`；需要主动升级时显式执行 `lovrabet update`。

## 全局 `--jq '<expr>'`

- **作用**：在**最终要打印的整段 JSON 字符串**上执行 **jq** 表达式（与手动 `… \| jq '<expr>'` 一致）。
- **适用**：仅当本次输出走 **`--format json` 或 `compress`** 时；若当前为 `pretty` 且你传了 `--jq`，管线会将格式**升格为 json** 再跑 jq。
- `--format compress --jq` 每个结果占一行紧凑 JSON。多条结果保持原顺序。需要缩进时用 `--format json --jq`。
- **信封**：表达式作用在**完整信封**上，取业务数据多用 **`.data…`**（例如 `.data.items`、`.data.datasets[]`）。
- **二进制**：按 **`JQ_PATH` → CLI 内置 sidecar jq → `PATH` 上的 jq** 的顺序解析。若显式设置了 **`JQ_PATH`**，它必须指向一个真实可执行文件；否则命令会直接报错，不会静默回退。

## 按任务控制输出

- 定位时先用[数据集筛选](dataset-discovery-workflow.md)等已有参数缩小请求，再用 `--jq` 提取标识和必要字段。它只减少 CLI 输出。保留同名候选，核对应用和唯一标识。权限判断遵循[权限指引](../guides/role-and-permission-workflow.md)。
- 统计时优先使用口径匹配的聚合。必须处理明细时用本地程序核对分页、唯一键和完整范围，保留分母和异常依据。不能把单页数量当作总数。
- 先检查命令是否成功。缺失字段或筛选失败不能当作零条记录。涉及写入、审批或投递时保留确认、版本和回读依据，不为改变展示而重复执行。

## 只读示例

首次理解业务结构时，按[数据集发现指引](dataset-discovery-workflow.md)一起读取字段和关联。已确认目标和所需信息时再用下列示例。判断业务规则时核对原文的适用范围、版本与例外。判断指标或状态时核对单位、分母、时间范围和枚举含义。缺少证据先补查，仍不明确时不下结论。

```bash
# 只取一条命令的完整定义
lovrabet schema --format compress --jq '[.data.services[] | select(.service=="dataset") | .commands[] | select(.command=="detail")]'

# 仅核对单个字段的定义，不用于判断跨表关系或完整校验规则
lovrabet dataset detail --code <datasetCode> --format compress --jq '.data | {code, fields: [.fields[] | select(.name=="status")]}'

# 已知字段定义，只需核对关联时，保留全部关联及来源表标识
lovrabet dataset detail --code <datasetCode> --format compress --jq '.data | {code, table, pk, relations}'

# 仅定位 SDK 文档章节，标题不能替代正文或证明操作可用
lovrabet dataset sdk-doc --code <datasetCode> --format compress --jq '.data | {code, headings: [.markdown | split("\n")[] | select(test("^#{1,3} "))]}'

# 当前用户的个人函数，按函数名保留所有同名候选
lovrabet personal-bff list --format compress --jq '[.data.items[] | select(.functionName=="loadOrders") | {id, functionName, version}]'

# 仅当任务只核对 ID 与原始状态码时使用，保留分页和服务端返回的状态说明
lovrabet data filter --code <datasetCode> --params '{"select":["id","status"],"orderBy":[{"id":"asc"}],"currentPage":1,"pageSize":20}' --format compress --jq '.data.result | {tableData, paging}'
```

## 不适用 `--jq` 的命令

声明式命令里若 **`hasFormat: false`**（例如 `lovrabet doctor`），输出由命令自控，**不参与**上述 `--format` / `--jq` 管线，传 `--jq` 无意义。
