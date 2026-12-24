# `.lovrabet.json` 配置参考

全局与项目配置共用 npm 包内的 `templates/config/lovrabet-config.schema.json`。顶层字段均可省略；每个本地别名必须填写非空的 `apps.<别名>.appcode`。`defaultApp` 也可以直接填写远端应用名称。单应用通常只用顶层配置。多应用可按别名分别覆盖用户 AK、环境、地区、风险等级和各服务地址，仅填写与公共设置不同的字段。

项目本地安装 CLI 后，可在配置中加入 `"$schema": "./node_modules/@lovrabet/lovrabet-cli/templates/config/lovrabet-config.schema.json"` 启用编辑器补全。全局安装时，Schema 位于 `npm root -g` 下的 `@lovrabet/lovrabet-cli/templates/config/lovrabet-config.schema.json`。运行 `lovrabet doctor` 即可检查字段，无需填写 `$schema`。


`.lovrabet.json` 保存用户凭证、默认应用偏好和连接设置。普通业务使用无需配置环境，沿用当前连接设置。AK 属于用户，不属于应用；默认 AppCode 是优先查询位置，不限制当前用户访问有权限的其他应用。

当前目录配置优先于全局配置；缺失字段再使用全局值。平台可见应用目录单独缓存在 `~/.lovrabet/cache/.../my-apps.json`。

首次使用可执行 `lovrabet config init` 配置全局节点。未执行时按默认中国大陆节点 `cn` 工作。

运行态 CLI 从 `.lovrabet.json` 读取配置。用 `lovrabet app list` 查看可用应用。用户希望记住当前目录的默认应用时，首次绑定用 `lovrabet workspace init`，切换已有绑定用 `lovrabet workspace use`。复用研发项目中的应用时，按目标 AppCode 或本地别名绑定；凭据和服务地址沿用运行态配置。绑定后用 `lovrabet doctor check` 核对默认应用、AK 来源和实际服务地址。

## 默认应用配置（常用）

```json
{
  "appcode": "app-xxxxxxxx",
  "accessKey": "<ACCESS_KEY>"
}
```

## 按名称绑定应用

```json
{
  "accessKey": "<ACCESS_KEY>",
  "defaultApp": "crm"
}
```

`defaultApp` 是应用名称绑定：先匹配本地 `apps.<alias>.appcode`，未命中时通过 cache / remote 解析远端应用名。本地别名不代表平台应用目录或访问权限。

## 多应用名称配置（可选）

需要为多个应用保留本地名称时，使用 `apps + defaultApp`，不同时设置顶层 appcode：

```json
{
  "accessKey": "<USER_ACCESS_KEY>",
  "defaultApp": "crm",
  "apps": {
    "crm": { "appcode": "app-crm" },
    "erp": {
      "appcode": "app-erp",
      "env": "daily",
      "accessKey": "<ERP_USER_ACCESS_KEY>",
      "runtimeDomain": "https://erp.example.com/api/runtime"
    }
  }
}
```

默认查 crm，使用顶层 AK。传入 `--app erp` 时连接 daily 并使用 erp 配置的用户 AK。erp 的 Runtime 请求使用 `https://erp.example.com/api/runtime`。其余服务分别继承公共路由；两个应用共用 AK 时，省略 erp 的 `accessKey` 即可。

本地无需登记所有有权限的应用。Agent 可通过应用目录发现其他目标，用显式参数进行查询，不改写默认配置。

## app cache

平台应用列表缓存路径：

```text
~/.lovrabet/cache/.../my-apps.json
```

这个 cache 由以下命令维护：
- `lovrabet app list`
- `lovrabet app list --no-cache`
- `lovrabet app pull`

## 顶层字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `appcode` | string | — | 默认查询的 AppCode |
| `accessKey` | string | — | 当前用户的 User Access Key（client-ak） |
| `env` | string | `production` | 共享的缺省连接环境 |
| `apps` | object | — | 本地应用配置，必填 appcode，可选 env、region、accessKey、riskLevel 和七项服务地址 |
| `riskLevel` | string | `write` | 允许执行的最高风险等级 |
| `defaultApp` | string | — | 应用名称绑定 |
| `region` | string | `cn` | 当前开放的官方节点：`cn` / `id` / `global`；默认 `cn` 可省略 |
| `userDomain` | string | 节点内置值 | 认证 API 的完整 HTTPS 基址 |
| `userCenterDomain` | string | 当前地区与环境的官方页面 | 企业用户中心浏览器页面的 HTTPS origin |
| `runtimeDomain` | string | 节点内置值 | Runtime HTTPS 基址覆盖 |
| `skillDomain` | string | 节点默认 | SkillHub HTTPS 基址覆盖 |
| `kbServiceDomain` | string | 节点内置值（如有） | KB Service HTTPS 基址覆盖，可含部署路径前缀（如 `/api/knowledge-base`）；仅无内置地址且无覆盖值时对应知识操作报错 |
| `harnessDomain` | string | 节点内置值（如有） | Harness 服务 HTTPS 基址覆盖 |

各 Domain 独立覆盖同名服务地址，官方配置和独立部署均采用相同的缺省规则。`config init` 可同时设置地区与服务地址。配置文件允许同时包含 `region` 和 Domain，服务地址按下方解析优先级确定。某项服务没有生效的显式地址时，CLI 使用生效地区和环境的内置地址，例如印尼节点的 `*.lovrabet.id`。Personal KB 管理和知识搜索使用 `kbServiceDomain`，不从其他 Domain 推导；`--kb-service-url` 仅覆盖本次搜索。执行 `lovrabet doctor` 可查看用户中心页面和五个服务的最终地址，缺少地址显示 `not configured`。访问 Harness 服务使用 `harnessDomain`；`studioDomain` 在此配置中无效。

`config init` 的完整模式切换、独立部署 JSON 和校验规则见 [配置管理](lovrabet-config-commands.md#config-init--初始化连接配置)。

## 解析优先级

项目顶层的同名配置覆盖全局配置。企业路由清单导入时转换为运行态服务地址。

- `kbServiceDomain` 仅使用自身的非空字符串或内置值；`harnessDomain` 未配置时使用内置值，配置时必须为非空 HTTPS 基址，允许挂载路径，禁止凭据、查询参数或片段。两者均不借用其他 Domain 或别名。
- 内置值由合并后的地区和连接设置决定；项目与全局均未配置 `region` 时使用 `cn`。请求失败不会切换地址。

- 选中本地应用后，`userDomain`、`userCenterDomain`、`runtimeDomain`、`skillDomain`、`kbServiceDomain`、`harnessDomain` 可逐字段覆盖对应公共地址。未配置的字段继续使用公共路由或当前地区与环境的内置值。浏览器页面 `userCenterDomain` 只接受 HTTPS origin，另外五个字段接受含部署路径的 HTTPS 基址。
- 凭证按 `所选应用 accessKey > 项目顶层 accessKey > LOVRABET_ACCESS_KEY > 全局顶层 accessKey` 取第一个非空值，纯空白也跳过。
- 环境按 `--env > 所选应用 env > 项目顶层 env > LOVRABET_ENV > 全局顶层 env > production` 取值。
- 应用目标：`--appcode > --app > 项目 defaultApp > 项目 appcode > LOVRABET_APPCODE > LOVRABET_APP > 全局 defaultApp > 全局 appcode`。兼容字段 app 可用于直接指定 AppCode。
- 应用名称先匹配本地映射，再解析远端名称。项目默认应用存在时，环境变量不能覆盖它；选定名称无法解析时返回错误，不退到低优先级目标。
- 独立 CLI 按所选应用的 `riskLevel`、项目顶层、`LOVRABET_RISK_LEVEL`、全局顶层的顺序取首个已设置的等级，缺省为 `write`。
- 输出格式与分页选项依次使用命令支持的参数、对应环境变量、项目配置、全局配置、内置默认值。

项目声明 `apps` 时整体替换全局映射。`--appcode` 使用唯一匹配该 AppCode 的本地应用配置。同一 AppCode 对应多个别名时，可同时传入与该编码匹配的 `--app` 指定别名。没有唯一匹配时按公共凭证与环境执行，服务地址同样来自公共配置，跳过默认应用的配置。

认证失败返回原始错误，不换 AK 或环境重试。普通业务命令不提供通用 `--access-key`；`auth login --access-key` 用于保存用户凭证。

## 默认应用与其他应用

`appcode` 是常用默认目标。`defaultApp` 提供按名称选择的方式，可指向本地名称或远端应用名；未传本次应用参数时，项目默认应用优先于环境变量和全局配置。

Agent 先查默认应用，没有合理匹配且用户未限定应用范围时，可通过 `app list` 发现同一 Runtime 地址、环境和 AK 下的其他已发布应用。输出中的本地别名只表明存在配置；访问其他部署或使用其他身份以本次任务授权为准。切换应用使用本次参数，不要求修改配置。权限错误不触发这种扩展查找。

用户明确要求记住默认目标时，才通过 `workspace init/use` 建立或修改绑定。

## 环境变量

| 环境变量 | 对应字段 |
|----------|----------|
| `LOVRABET_APPCODE` | `appcode` |
| `LOVRABET_ACCESS_KEY` | `accessKey` |
| `LOVRABET_ENV` | `env` |
| `LOVRABET_RISK_LEVEL` | `riskLevel` |
| `LOVRABET_FORMAT` | 命令默认输出格式 |
| `LOVRABET_PAGE_SIZE` | 查询默认分页大小 |
| `LOVRABET_VERBOSE` | verbose |
| `LOVRABET_APP` | 当前应用名 |

## 查找与合并

| 作用域 | 查找目录 | 文件名优先级 |
|--------|---------|------------|
| 当前目录 | `process.cwd()` | 仅 `.lovrabet.json` |
| 全局级 | `~` | 仅 `.lovrabet.json` |

合并策略：
- 标量字段通常由当前目录覆盖全局配置；凭证和环境按上述优先级单独解析
- `defaultApp`：当前目录显式声明 > 全局 `defaultApp`
- `apps`：当前目录显式声明时整体覆盖全局 `apps`；当前目录未声明时使用全局 `apps`
- `inherit` 不是受支持的配置项；旧字段会被忽略，可用 `lovrabet config delete inherit` 清理

因此，`lovrabet config init` 固定更新全局连接配置；当前目录文件中的兼容路由字段仍可能覆盖全局同名字段。初始化后可执行 `lovrabet doctor` 查看最终生效值。

已有顶层连接配置继续生效；绑定或切换应用无需重写它，riskLevel 与自定义 Domain 保留。

## 示例

### 全局 AK + 默认应用

```json
{
  "accessKey": "<ACCESS_KEY>",
  "defaultApp": "crm"
}
```

### 当前目录名称绑定

```json
{
  "defaultApp": "crm"
}
```
