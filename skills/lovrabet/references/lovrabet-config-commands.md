# config — 配置管理

读写 `.lovrabet.json` 中的用户意图配置。配置文件完整字段说明见 [lovrabet-config.md](lovrabet-config.md)。

> **边界**：平台应用目录不在 `.lovrabet.json`。应用目录缓存位于 `~/.lovrabet/cache/...`，平时由 `app list` 驱动更新；`app pull` 只是手动刷新入口。

## config init — 初始化连接配置

固定写入全局配置 `~/.lovrabet.json`，不需要额外的作用域参数。它只配置连接路由，不登录、不保存 AccessKey，也不建立当前目录的应用绑定。

交互模式用方向键选择 `Mainland China (cn)`、`Indonesia (id)` 或 `Global (global)`。非交互且未传 region/Domain 时默认 `cn`。自动化示例：

```bash
# 云端只需选地区
lovrabet config init --region id

# 独立部署按需设置服务 Domain，或导入清单
lovrabet config init --domain-config ./lovrabet-domains.json
```

部分覆盖示例：设置全局 Runtime 基址和印尼节点。这条命令重建全局路由。全局配置中还要保留的服务地址，须在本次命令中一并传入或通过部署清单导入。逐项解析所选应用、项目和全局配置后，仍无显式地址的服务使用生效地区和环境的默认值。

```bash
lovrabet config init --region id --runtime-domain https://gateway.example.com/custom/runtime
```

- `--region` 接受当前启用的 `cn` / `id` / `global`；默认 `cn` 不保存冗余字段。
- 只提供企业 Domain 或企业清单会清除全局 `region` 和旧 Domain/routing，再保存本次企业配置；无需先选择地区。
- 只传 `--region` 会清除全局旧 Domain/routing，并使用地区默认地址。
- AccessKey、env 和应用绑定保持不变。

### 可选 Domain 覆盖值

支持 `userCenterDomain`（浏览器页面）、`userDomain`（认证 API）、`runtimeDomain`、`skillDomain`、`kbServiceDomain` 和 `harnessDomain`，均可省略。某项服务在所选应用、项目和全局都没有显式地址时，使用生效地区和环境的内置地址。Personal KB 管理和搜索使用 `kbServiceDomain`，定时接口使用 `harnessDomain`。在目标项目运行 `lovrabet doctor`，核对 `Connection Endpoints` 中生效的服务地址和挂载路径。

版本化企业路由清单可只包含需要覆盖的字段，`domains` 也可以为空：

```json
{
  "protocol": "lovrabet-routing/v1",
  "kind": "enterprise",
  "domains": {
    "runtimeDomain": "https://runtime.customer.example.com"
  }
}
```

其他工具可能要求完整清单中的其他字段；Lovrabet CLI 仅校验并保存自己使用的 Domain，忽略其他消费者的 Domain、CDN 或数据库字段。各值可写为 HTTPS 字符串，或带 `lovrabet-cli` / `default` 的对象；当前消费者专属值优先；该值未提供或为 null 时使用 `default`。目标项目和所选应用可以覆盖清单导入的全局地址。字段已提供但最终没有可用的消费者地址，或地址为空、格式错误时会报错。

支持扁平 JSON 配置。也可使用 `--user-center-domain`、`--user-domain`、`--runtime-domain`、`--skill-domain`、`--kb-service-domain`、`--harness-domain`。显式 flag 覆盖扁平文件的同名字段；版本化企业清单中的服务地址须在清单内配置。可同时传入 `--user-center-domain`，它作为 CLI 顶层页面配置保存。

导入时解析当前消费者的地址，写入全局配置中的同名服务字段。初始化只修改全局配置，项目配置仍参与运行时解析，具体顺序见 [配置解析优先级](lovrabet-config.md#解析优先级)。初始化后可用 `lovrabet doctor` 核对实际生效的 Domain。

V3 部署的每个服务 Domain 填写完整 HTTPS 基址，包括部署路径。设备登录使用 `userDomain`，Runtime SDK 使用 `runtimeDomain`，浏览器登录页使用 `userCenterDomain` 的 HTTPS origin。只有所选地区没有该服务内置地址且未配置覆盖值时，对应操作才要求提供地址；请求失败不会切换服务地址。`--kb-service-url` 仅覆盖单次搜索，不写入配置。

## config list — 查看完整配置

以 JSON 格式输出当前合并后的完整配置。

```bash
lovrabet config list
# 或
lovrabet config          # list 是默认子命令
```

无需参数。输出包含所有配置项的合并结果（当前目录 + 全局级）。

## config get — 读取配置项

读取单个配置项的值（读取合并后的结果）。

```bash
lovrabet config get <key>
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `<key>` | string | **必填** — 配置键名（如 `appcode`、`env`、`riskLevel`） |

**示例**：

```bash
lovrabet config get appcode
# 输出: app-xxxxxxxx

lovrabet config get region
# 输出: compress
```

## config set — 写入配置项

写入配置项到 `.lovrabet.json`。

```bash
lovrabet config set <key> <value>
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `<key>` | string | **必填** — 配置键名 |
| `<value>` | string | **必填** — 配置值 |

| Flag | 类型 | 默认 | 说明 |
|------|------|------|------|
| `--global` | boolean | false | 写入全局配置 `~/.lovrabet.json` |

**风险等级**：`write`

> **作用域规则**：`config set` 是高级本地配置维护命令。默认写当前目录的 `.lovrabet.json`；如果当前目录没有本地配置文件且未传 `--global`，CLI **拒绝执行**，避免静默写入全局。常规使用优先通过 `auth login`、`app list`、显式 `--app` / `--appcode` 完成操作。

**示例**：

```bash
# 写入当前目录配置（默认；须在含 .lovrabet.json 的目录下执行）
lovrabet config set region cn

# 写入全局配置（任意目录可用，需用户明确意图）
lovrabet config set region cn --global

# 只覆盖 erp 的 Runtime 地址，并核对本次路由
lovrabet config set apps.erp.runtimeDomain https://erp.example.com/api/runtime
lovrabet config get apps.erp.runtimeDomain
lovrabet doctor --app erp

# 为已有本地应用配置单独的环境和用户 AK
lovrabet config set apps.erp.env daily
lovrabet config set apps.erp.accessKey <ERP_USER_ACCESS_KEY>
```

> **安全边界**：`riskLevel` 是 CLI 保护字段，`config set riskLevel ...` 与 `config delete riskLevel` 均会被拒绝，避免 Agent 或脚本静默提高风险权限。风险等级由授权人员维护。独立 CLI 按所选应用的 `riskLevel`、项目顶层、`LOVRABET_RISK_LEVEL`、全局顶层的顺序取首个已设置的等级，缺省为 `write`。

## config delete — 删除配置项

从 `.lovrabet.json` 中移除一个配置项。

```bash
lovrabet config delete <key>
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `<key>` | string | **必填** — 要删除的配置键名 |

| Flag | 类型 | 默认 | 说明 |
|------|------|------|------|
| `--global` | boolean | false | 操作全局配置 |


**风险等级**：`write`

例如 `lovrabet config delete apps.erp.runtimeDomain` 会让 erp 恢复使用公共 Runtime 路由。

`lovrabet config delete apps.erp.accessKey` 会保留 erp 的 AppCode 和环境，让该应用继承公共凭证。

> **作用域规则**：与 `config set` 一致。无本地配置文件且未传 `--global` 时拒绝执行。

## 参考

- [SKILL.md](../SKILL.md)
- [lovrabet-config.md](lovrabet-config.md) — 完整配置字段参考
