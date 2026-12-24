# auth — 认证管理

Lovrabet CLI 只使用 User Access Key（client-ak）认证。平台按请求携带的用户 AK 判断身份，再校验目标应用与实际操作权限。

## auth login — 验证身份或登录

```bash
lovrabet auth login
lovrabet auth login --non-interactive
lovrabet auth login --global
```

**行为**：
- 默认写入全局配置 `~/.lovrabet.json`
- 只保存所选作用域的顶层用户 accessKey；所选应用、项目顶层配置或环境变量可覆盖全局存储值
- 兼容场景可用 `--project` 写入当前目录本地配置；常规使用不需要
- 已有有效 AK 时直接核验身份，不重复写入。换号使用 `--force`。首次授权由用户在本机选择浏览器或隐藏输入。手动配置可在用户中心页面 `/user/ak` 创建凭据。
- `auth login` 不支持 `--yes`。无凭据时 `--non-interactive` 非零退出。CI 使用秘密管理机制注入 `LOVRABET_ACCESS_KEY`。只读预检使用 `auth info`。
- 登录返回 `saved=true` 且 `authenticated=false` 时，其他凭据仍优先。停止依赖新身份的操作，保留原配置，沿用业务命令的应用参数执行 `lovrabet auth info` 核对实际用户。
- `lovrabet auth device` 可独立发起浏览器授权。传入 `--url-only` 时仅发起，随后由同作用域的 `auth status --check` 检查并完成授权。不要在对话或日志中暴露 AK 和完整授权链接。

复用已保存的 AK 时，`auth login` 和 `auth info` 会核对凭据来源的认证 API 基址（含挂载路径）。保存新 AK 时还会核对用户中心地址。目标不一致时停止操作，保留配置，沿用原应用参数用 `lovrabet doctor` 核对部署和凭据来源。不要自动更换凭据、修改地址或重试。

## 配置节点与认证的边界

- 先用 `lovrabet doctor` 核对当前连接。仅在需要且获授权时用 `lovrabet config init` 配置官方节点或独立部署 Domain，缺少 AK 本身无需重设连接
- `auth login` 不接受 region 或 Domain 参数，也不会清除其他配置
- 后续切换节点继续使用 `config init --region <region>`；精确调整使用 `config set/delete`

## auth logout — 清除本地 accessKey

```bash
lovrabet auth logout
```

清除所选作用域的顶层 accessKey 和匹配的待授权记录；所选应用、另一作用域或环境变量中的凭证仍可能用于请求。

## auth status — 查看当前认证状态

```bash
lovrabet auth status
```

会显示：
- 当前是否已配置 accessKey
- 实际请求凭证的来源（所选应用、项目顶层、环境变量或全局顶层）
- 非默认环境提示；默认不显示 `Environment` 行，实际服务地址通过 `lovrabet doctor` 核对
- 所选 global / project 作用域存储的顶层 AK，与实际请求凭证分别标注并脱敏

已有非空 AK 时，`--check` 只检查是否已配置，不校验远端权限；远端身份使用 `auth info` 查询。没有非空 AK 但存在未过期的设备授权码时，`--check` 需要写权限才能兑换设备码，成功后将 AK 保存到该授权指定作用域的顶层配置；仅需查看本地状态时不加 `--check`。

## auth info — 查看当前 AK 对应的登录用户

```bash
lovrabet auth info
```

标准部署调用下列接口。独立部署在配置的 `userDomain` 后追加 `/identity/v1/login-user-info`。

```text
GET /api/auth/identity/v1/login-user-info
X-User-AK: <redacted>
```

会返回：

- 当前 AccessKey 对应的登录用户信息
- 使用 `data.user.userId` 读取用户 ID，使用 `data.user.username` 读取登录账号，使用 `data.user.nickname` 读取昵称。已有脚本可继续读取 `id`、`userName` 和 `loginName`。服务端仅返回 `username` 时，两个账号别名均使用该值。
- `meta.env`：实际环境标识，用于排障；该标识不能替代最终服务地址，地址通过 `lovrabet doctor` 核对

**适用场景**：

- 你刚切换了 AK，想确认当前命令实际在用谁的身份
- 同一台机器上多人轮流调试，怀疑当前 AK 不是自己的
- 业务命令能执行，但结果明显不像预期，需要先确认身份再继续排查
- 后续任何命令需要“当前登录用户身份信息”作为判断条件时，先执行这一条

**Agent 规则**：

- 不要凭 `defaultApp`、缓存内容或最近一次登录记录去猜当前登录用户
- 遇到“当前用户是谁 / 当前 AK 属于谁 / 当前人是否有权限看到这些应用或数据”这类问题，统一先调 `lovrabet auth info`
- 先拿到身份，再继续做 app 决议、权限判断、结果解释或排障

## 认证优先级

```
所选应用 accessKey
  ↓
项目顶层 accessKey
  ↓
环境变量 LOVRABET_ACCESS_KEY
  ↓
全局顶层 accessKey
```

跳过空值和纯空白。CI 通过环境变量注入 AK 时，先确认目标应用和项目顶层均未配置非空 AK。`auth status` 和 `doctor` 可查看实际来源。

`auth login --access-key` 是保存参数，不是通用请求参数。默认应用与配置规则见 [配置参考](lovrabet-config.md)。已选中的 AK 认证失败时不自动重试其他 AK。

## 与 app cache 的关系

一旦配置了 AK：
- `lovrabet app list` 可以直接查询当前 AK 在平台上的应用目录
- 结果会缓存在 `~/.lovrabet/cache/<env>/<ak-fingerprint>/<runtime-fingerprint>/my-apps.json`

`auth login` 本身不会主动把应用目录写进 `.lovrabet.json`。

## 参考

- [SKILL.md](../SKILL.md)
- [lovrabet-config.md](lovrabet-config.md)

### 身份与业务范围

`auth status` 输出 `Status: valid` 只表明存在 AK。用 `auth info` 核验身份，用目标应用的实际请求核验业务权限。认证失败时，在原工作目录保留业务命令的应用选择与环境。用 `lovrabet auth status` 核对生效的凭证来源，用 `lovrabet doctor` 核对目标应用、环境和服务地址；原命令显式指定了 `--app` 或 `--appcode` 时沿用相同参数。报告受阻操作、实际错误和诊断差异，保留当前凭证与配置。业务参数中的企业或应用筛选不授予权限，不从这些值推断当前用户所属企业。
