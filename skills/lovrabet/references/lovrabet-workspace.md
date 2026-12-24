# workspace — 工作目录配置

`workspace` 用来给**当前工作目录**设置优先查询的默认应用；默认值不限制查询当前用户有权限的其他应用。适合 WorkBuddy、Agent 项目目录、客户交付目录这类“打开一个目录就知道默认操作哪个应用”的场景。

它解决的是本地使用体验，不是平台权限配置：

- 配置文件固定写到当前目录的 `.lovrabet.json`
- 不写 AccessKey
- 不同步远端应用目录
- 不影响其他目录

## 命令

```bash
lovrabet workspace init --appcode <appcode>
lovrabet workspace init --app <name>
lovrabet workspace use --appcode <appcode>
lovrabet workspace use --app <name>
```

`init` 和 `use` 对应不同的目录生命周期：

- `init`：只为尚未绑定应用的目录建立 Lovrabet 应用上下文；已有绑定时停止并提示使用 `use`
- `use`：只修改已有应用绑定；尚未绑定时停止并提示先使用 `init`

当前目录明确设置了非空顶层 `appcode`，或当前目录的 `defaultApp` 指向合并配置中的有效别名时，视为已有活动绑定；旧字段、未选中的 alias 和无效 `defaultApp` 不算绑定。配置文件只包含 `format`、域名等非应用字段时，仍可执行 `init`。

## 参数

| 参数 | 说明 |
|------|------|
| `--app <name>` | 本地别名直接使用已配置的 AppCode。未匹配时，用当前 AK 查询可访问的已发布应用 |
| `--appcode <code>` | 唯一匹配本地应用配置时绑定该别名，其他情况直接写入 AppCode。无需远端查询 |

必须且只能传 `--app` 或 `--appcode` 之一。

## 写入效果

以下示例从尚未绑定应用的新目录开始，按顺序执行；只设置默认应用，不新增连接设置。已有连接设置会保留，无需为绑定应用选择环境。

使用没有匹配本地别名的 AppCode：

```bash
lovrabet workspace init --appcode app-64e32817
```

当前目录 `.lovrabet.json`：

```json
{
  "appcode": "app-64e32817"
}
```

用业务名称绑定默认应用：

```bash
lovrabet workspace use --app crm
```

当前目录 `.lovrabet.json`：

```json
{
  "defaultApp": "crm",
  "apps": {
    "crm": {
      "appcode": "app-64e32817"
    }
  }
}
```

## 注意事项

- 本地应用可共享顶层 AK，也可通过 `apps.<name>.accessKey` 和 `apps.<name>.env` 指定凭证与环境，七项服务地址也可分别覆盖。详见 [配置参考](lovrabet-config.md)。
- 临时查询使用本次应用参数即可；核对身份时，将相同参数传给 `auth info`。
- 不要主动创建或修改工作目录配置；只有用户明确要求“初始化当前目录”“记住这个应用”“绑定这个工作目录”等语义时，才执行 `workspace init/use`
- 执行前先判断当前目录状态：没有应用绑定用 `workspace init`，已有应用绑定用 `workspace use`
- 如果连续多次在同一目录使用同一个 app 或 appcode，可以提醒用户是否要写入当前目录 `.lovrabet.json`，但必须先得到明确同意
- 通过远端名称绑定时，CLI 要求有效 AK 并检查发布状态。本地别名直接建立配置绑定，业务操作仍由服务端鉴权。
- 如果只是临时执行一次命令，优先直接在目标命令上传 `--app` 或 `--appcode`
