# 运行态角色与权限

用于管理业务人员的角色、角色成员，以及页面、菜单和数据集权限。

只在目标应用、角色、人员和资源都能唯一确认时执行写入。推荐顺序是：**先读取，再预览，最后确认写入**。

## 开始前

1. 使用明确的 `--appcode <code>`、`--app <name>` 或已经确认的当前应用。
2. 使用 `lovrabet role list` 获取真实角色 ID、`roleCode` 和类型。
3. 写操作先加 `--dry-run` 检查目标和变更内容。
4. 只有用户明确授权后才去掉 `--dry-run` 并加 `--yes`。

角色名称可能重复。命令接受角色名称时，如果不能唯一匹配，应改用角色 ID。

## 角色

### 查询角色

```bash
lovrabet role list --format compress
lovrabet role list --type CUSTOM --name 销售 --format compress
lovrabet role detail --id <roleId> --format compress
```

`role list` 返回角色的稳定业务标识 `roleCode`。Runtime 按角色类型保护默认角色。CLI 根据接口返回的 `roleType` 展示 `builtin`，`ADMIN`、`USER`、`OWNER` 为 `true`，`DEV`、`CUSTOM` 为 `false`。手工创建的 `USER` 同样受默认角色保护。

### 创建、更新和删除角色

```bash
lovrabet role create --name <roleName> --role-code <roleCode> --remark <remark> --dry-run --format compress
lovrabet role create --name <roleName> --role-code <roleCode> --remark <remark> --yes --format compress

lovrabet role update --id <roleId> --role-code <newRoleCode> --dry-run --format compress
lovrabet role update --id <roleId> --name <newName> --dry-run --format compress
lovrabet role update --id <roleId> --remark <newRemark> --yes --format compress

lovrabet role delete --id <roleId> --dry-run --format compress
lovrabet role delete --id <roleId> --yes --format compress
```

- 创建时 `--type` 默认 `CUSTOM`，也可指定 `USER`、`DEV`、`ADMIN` 或 `OWNER`。角色写入需要目标应用的管理权限。
- 默认角色不能删除。`ADMIN`、`DEV` 不能更新。`USER`、`OWNER` 的改名请求会保留原名，更新后用返回的 `after` 核对实际生效的字段。
- `--role-code` 最长 64 个字符且全局唯一；创建时省略则由服务端使用角色 ID，更新时可以单独修改。
- 备注只能设置为非空内容，不能用空字符串清除。
- 删除可能影响已有成员和权限；必须先确认角色确实不再使用。

## 角色成员

```bash
lovrabet role user-add --role <roleId|exactName> --user <userId> --expect-user-count <count> --dry-run --format compress
lovrabet role user-add --role <roleId|exactName> --user <userId> --expect-user-count <count> --yes --format compress

lovrabet role user-remove --role <roleId|exactName> --user <userId> --expect-user-count <count> --dry-run --format compress
lovrabet role user-remove --role <roleId|exactName> --user <userId> --expect-user-count <count> --yes --format compress
```

- `--user` 使用完整用户 ID（字符串，保留大小写和前导零，例如 `cid:Ac-42`、`00042`）；添加时该人员必须已经属于目标应用。
- `selector.userId` 和 `before/after.userIds` 均输出字符串。
- `--expect-user-count` 用于防止读取后成员数量已变化，建议每次写入都提供。
- 重复添加已有成员或移出不存在的成员不会重复写入。
- OWNER 成员不能用这些命令调整。
- 如果人员身份不明确，停止写入并要求用户确认用户 ID。

## 页面权限

先读取页面权限：

```bash
lovrabet permit page-get --menu-id <menuId> --format compress
```

只设置明确指定的权限槽位，其他槽位保持不变：

```bash
lovrabet permit page-set --menu-id <menuId> --menu-roles <roleIdsOrNames> --dry-run --format compress
lovrabet permit page-set --menu-id <menuId> --row-roles SELF --yes --format compress
```

可用参数：

- `--menu-roles`
- `--create-roles`
- `--update-roles`
- `--delete-roles`
- `--detail-roles`
- `--export-roles`
- `--row-roles`

多个角色用英文逗号分隔。`SELF` 只用于 `--row-roles`。

## 菜单权限

查看一个角色的菜单访问结果：

```bash
lovrabet permit role-menus --role <roleId|exactName> --format compress
```

授权或撤权：

```bash
lovrabet permit role-menus-set --role <roleId|exactName> --grant --menus <menuIds> --dry-run --format compress
lovrabet permit role-menus-set --role <roleId|exactName> --revoke --menus <menuIds> --yes --format compress
```

`--grant` 与 `--revoke` 必须且只能选择一个。多个菜单 ID 用英文逗号分隔。

## 数据集权限

查看一个角色的数据集权限：

```bash
lovrabet permit dataset-get --role <roleId|exactName> --format compress
```

只关心某一个数据集时，用 `--jq` 按 `datasetCode` 取目标条目，不要输出整份清单。省略 `--role` 读取应用级权限配置，加 `--role` 读取该角色的有效权限：

```bash
lovrabet permit dataset-get --role <roleId|exactName> --format compress \
  --jq '.data.datasets[] | select(.datasetCode == "<datasetCode>")'
```

| 结果 | 含义与下一步 |
| --- | --- |
| 有一条输出 | 目标数据集的权限条目。`dataPermitList` 按动作列出权限。 |
| 没有任何输出 | 该 `datasetCode` 在当前应用未匹配，既不是放行也不是拒绝。先用 `dataset list --code <datasetCode>` 核对 code 与应用，不继续推断权限。 |
| 带 `--role`，动作的 `allowed` 为 `true` 或 `false` | 该角色对该动作的有效结果，只用于该角色和该动作的判断。管理员角色的各动作均为 `true`。 |
| 不带 `--role`，动作的 `rolePermit` 为 `null` | 该数据集的这个动作没有单独配置。这不等于放行或拒绝，有效结果还受应用级统一配置影响。判断某角色能否执行时，改用 `--role` 读取有效结果。 |
| 不带 `--role`，动作的 `rolePermit` 为角色列表 | 该动作已单独配置，列表是可展示的被授权对象。`id` 为 `0`、`-1`、`-2` 的条目分别表示仅自己、全部角色、公开，开发角色不在列表中展示。判断某角色能否执行时，改用 `--role` 读取有效结果。 |
| `rolePermit` 为空列表 | 该动作已单独配置，但没有可展示的被授权对象。不据此判断放行或拒绝，改用 `--role` 读取有效结果。 |

以实际返回的字段为准。后续写操作仍由当前执行身份、目标动作和该操作的授权决定。

授权或撤权：

```bash
lovrabet permit dataset-set --role <roleId|exactName> --grant --datasets <datasetCodes> --actions <actions> --dry-run --format compress
lovrabet permit dataset-set --role <roleId|exactName> --revoke --datasets <datasetCodes> --actions <actions> --yes --format compress
```

动作值：

- `DATA_CREATE`
- `DATA_UPDATE`
- `DATA_DELETE`
- `DATA_DETAIL`
- `DATA_EXPORT`
- `DATA_ROW`

多个数据集或动作使用英文逗号分隔。

## Backend Function 动作与多角色

| Dataset 操作 | 需要的动作权限 |
| --- | --- |
| `filter`、`getList`、`aggregate` | `DATA_ROW` |
| `getOne`、`findOne` | `DATA_DETAIL` |
| `create`、`batchCreate` | `DATA_CREATE` |
| `update` | `DATA_UPDATE` |
| `delete` | `DATA_DELETE` |

普通 Backend Function 和 `byTable` 都按目标数据集及实际动作校验。多角色取有效动作授权的并集；一个角色只给查询、另一个角色给创建时，用户可以分别执行获准的动作，不以角色顺序决定。

`SELF` 表示数据范围，不是另一个角色，也不授予创建或修改权限。不要从 `SELF` 推断所有接口都会返回相同范围；以对应操作的可信契约及实际返回为准。配置关联后，主查询带出的关联字段、标签与子表数据沿用主授权；单独查询子数据集仍需子数据集的动作权限。

## 安全边界

- 只有 ADMIN 或 OWNER 可以执行页面、菜单和数据集权限写入。
- ADMIN 和 OWNER 拥有完整运行权限，不作为页面、菜单或数据集权限调整目标。
- 权限设置只修改显式选择的页面槽位、菜单或数据集动作。
- 菜单或数据集权限不能撤销最后一个角色；需要先为另一个角色授权，再执行撤权。
- dry-run 只预览请求，不代表已经获得授权，也不代表变更已经生效。
- 写入后重新执行对应读取命令，核对角色、成员或权限结果。
- 遇到权限不足、目标不存在、成员数量变化或候选不唯一时停止，不更换身份、不猜测目标。
