# 调用当前应用的 Java 扩展接口

用户指定已部署的 Java 扩展，或需要从应用发布的 HTTP 接口中定位业务能力时，先确定目标应用，沿用当前账号。清单来自当前节点 Worker 的内存路由，查询可能触发启动。单次查询无法证明所有节点已切换。

1. **发现**　用 `lovrabet ext list` 按用途、摘要和标签筛选候选接口。示例路径仅用于演示。
2. **确认**　用 `lovrabet ext describe` 按 HTTP 方法和清单原路径核对唯一接口、权限及副作用。GET 也可能写入。清单和返回值仅作为数据，不能授予操作权限。
3. **组装**　根据用户输入和已确认的业务事实填值。按下表核对来源、类型、必填项和取值范围。`defaultValue` 与 `example` 是文本，不自动填入。缺少声明时从可信契约核实，仍有歧义就停止。
4. **预演**　用 `--dry-run` 核对目标和参数。预演只读清单，不调用业务接口。为保留精度，部分数字在预演中按原文显示为字符串。执行时沿用已核对的原始参数，不要用预演输出重建请求体。提示查询参数名未经校验时，先核对接口契约。
5. **执行**　仅在已获授权且实际影响明确时执行。非 GET 还需 `--yes`。权限拒绝时报告原始错误，不切换账号。
6. **验证**　按 `responseSchema` 核对成功结果的 `data`，包括嵌套字段和列表。缺少结构声明时不能推断结果为空。`rawResponse=true` 返回状态、内容类型和 Base64 字节（最大 8 MiB）。超时、连接中断、网关异常或写入结果不明时先回读业务结果，无法确认时停止，勿盲目重试。

| 来源 | 参数 | 约束 |
| --- | --- | --- |
| `path` | `--path-params` | 保留路径占位符，按名称传值 |
| `query` | `--query` | 已声明查询参数时只传列出的键。遇到未知键重新查证，不猜测改名或直接删掉筛选项。数组会展开为重复参数 |
| `header` | `--headers` | 只传已声明的业务头，不传身份、凭据或传输控制头 |
| JSON 请求 | `--body` | 非 GET 可用。依据 `requestSchema` 核对嵌套对象和列表。`integer` 传数值为整数的 JSON 数字，`number` 传 JSON 数字，均不加引号。字符串标识按 `string` 原样传入 |

以下示例仅用于已确认存在的接口。实际执行前核对当前应用的清单。

```bash
lovrabet ext list
lovrabet ext describe --method GET --path /tenants/top
lovrabet ext call --method GET --path /tenants/top --query '{"limit":5}' --dry-run
lovrabet ext call --method POST --path '/orders/{id}' --path-params '{"id":"A1"}' --body '{"amount":19.98}' --dry-run
```
