# Skill 创建、更新与发布工作流

`lovrabet skill create/validate/install/list/push` 用于当前应用下 personal/company 业务 Skill 的本地开发和同步。Builtin Skill 由 sandbox 镜像或 CLI Built-in Skill 安装源提供，不通过 `lovrabet skill install` 拉取。

## 目录约定

新草稿可放在当前项目 `.agents/skills/<skillCode>/` 下。更新已有 Skill 时使用与目标来源一致的可编辑目录。

- `skillCode` 使用简短英文 kebab-case，不超过 64 字符。
- `SKILL.md` 必须位于 Skill 目录根部。
- `skill create` 生成 `SKILL.md` 和模板引用的文件。新草稿无需 `lovrabet.skill.json`。安装、同步或推送时由 CLI 管理这份元数据，不手写、不复制其他对象的标识，也不在包内保存凭证。
- 需要较长规则、schema、示例或脚本时，放入 `references/`、`scripts/` 或 `assets/`，并在 `SKILL.md` 中说明读取时机。
- `SKILL.md` frontmatter 中 `name` 固定写稳定 `skillCode`，不要写展示文案；面向用户的业务展示名写顶层 `displayName`，即使展示名暂时等于 `skillCode` 也应显式保留。
- 顶层 `example` 是一条用户可以直接发送的推荐话术；调用方可展示或填入 `/skillCode <example>`，但它不参与 Agent 隐式路由。
- `example` 必须从 `description` 已覆盖的应触发场景中选取一个具体、典型诉求，并保留该场景的关键业务对象或变量，例如产品资料 Skill 可写 `example: 校验并导入这份产品资料`；不要写“处理这个业务 Skill”等与能力无关的泛化占位句。
- `example` 可选；缺失、空白或不是单个标量时，`lovrabet skill validate` 会给出本地建议。它和[发布扫描告警](#发布扫描告警)分开处理。
- 不要把正文说明、内部 CLI 命令、执行步骤或多个示例写入 `example`，也不要自动生成该字段。

### Thin Prompt，Thick Skill

用户 Prompt 只表达本次任务相对于稳定契约发生变化的目标、对象、范围等变量；稳定规则、执行步骤、能力标识、输出契约、安全边界和降级策略由业务 Skill 承载，不要求用户重复输入。

- `example`：从 `description` 的应触发场景中抽取的一句最简典型诉求，仅用于用户可见的调用提示。
- `description`：说明触发语义以及何时使用或不使用。
- `SKILL.md` 与其明确引用的 `references/`：承载完整稳定契约。

如果用户必须在每次 Prompt 中重复 Skill 名称、内部命令或完整规则才能正确触发和执行，应优先补齐 `description` 或 Skill 契约，而不是继续加长 Prompt。

## 指标分析类 Skill 的消费契约

涉及统计、费用分析或经营报告时，读取 [指标查询与分析](../guides/metric-consumption.md)。稳定规则在 Skill 中维护，不要求用户每次提示。

业务 Skill 至少明确：

- **指标选择**：AppCode、稳定指标名、可信入口与业务含义，禁止只按相似名称选择。
- **输入与范围**：用户可变参数、固定条件和权限边界；业务范围不能覆盖权限。
- **结果与失败**：结果结构、单位、零与未知的区别，以及能力缺失、契约不足或执行失败时的处理。

按任务涉及的能力补充规则，不要求每个指标具备所有分析能力：

- 涉及时间时，明确周期、时区、统计事件和区间边界；涉及占比或重聚合时，核对分母、样本集合及可信公式。
- 涉及分页、去重或关联归因时，说明完整性判断和缺失数据对结论的影响，并用独立核验样例验证相关边界。
- 需要原因分析或不同报告形式时，明确授权证据入口与输出要求；相同事实不因报告类型改变。
- 来源提供可核验版本时保留版本证据；未提供时说明追溯限制，不编造版本或要求额外版本机制。

只绑定实际可用能力；命令和结果字段以真实契约为准。不在业务 Skill 中复制 SQL/BFF 计算实现，或把示例数值、单客户阈值和演示命令当作通用规则。

## 新建

```bash
lovrabet skill create --name "<skillCode>" --type read --target .agents/skills
```

逐项填写正文和引用文件中的占位符，核对触发条件、权限、读写边界、失败处理和输出，再运行 `lovrabet skill validate --dir .agents/skills/<skillCode> --strict`。即使校验通过，也要用应触发和不应触发的示例核对内容。只请求草稿时到此为止。

业务 Skill 模板类型仅支持 `read | write`。Agent 必须根据业务目标显式传入 `--type`；无法判断是否存在业务副作用时，停止并请求澄清。仅查询、汇总或核对且不改变业务状态时选择 `read`；涉及创建、更新、删除、状态流转、发送、发布或上传等业务副作用时选择 `write`，并在 Skill 契约中定义预览、用户确认、正式执行、读回核对和失败恢复。

`displayName` 是给人看的展示名，`description` 是触发依据，要说明 Skill 做什么、什么时候使用、什么时候不要使用；`example` 则是与其中一个应触发场景强相关、推荐给用户直接发送的最简典型话术，不承担触发判断。

## 更新

先核对当前应用、稳定 ID、`skillCode`、来源范围和版本。宿主要求登记编辑意图时，先登记并核对返回的来源。已有工作目录时确认其对应同一对象，尤其注意同名 personal 与 company 的有效链接优先指向 personal。来源不明、身份不符、只读或版本变化时停止，不能通过改写元数据切换目标。

仅当缺少本地来源且用户要求绑定当前项目时，用 `lovrabet skill install --project --code <skillCode> --format compress` 安装并复核链接。保留原标识和范围，按授权编辑 `SKILL.md` 与必要资源。编辑 company 与提交审核分别核对授权。只要求修改草稿时不提审，也不默认改为 personal。只有明确要求另存个人版时，才使用不同且可用的 `skillCode` 新建独立草稿。

### 配置 YAML frontmatter

当用户要求修改展示名、推荐话术、读写类型或其他明确字段时，直接编辑目标 `SKILL.md` 顶部的 YAML frontmatter：

- 只修改用户明确指定的字段，保留其他字段和 Markdown 正文。
- `name` 是稳定 `skillCode`，普通配置任务不得修改。
- `displayName` 根据用户实际展示诉求填写人类可读名称。
- `example` 从 `description` 已覆盖的应触发场景中选一句具体、典型、用户可直接发送的话术。
- `metadata.type` 只能是 `read` 或 `write`。
- 不创建或开启 `metadata.internal`；未知字段默认保留，语义不明确时不修改。

修改后执行 `lovrabet skill validate --dir <dir> --strict`，复核本次差异。获得发布授权后，按原范围生成流程图并预演。配置修改本身不授权发布。

推荐用户话术：

> 请把企业 Skill `<skillCode>` 的 YAML frontmatter 中 `displayName` 改为「<展示名>」，保持 `name` 不变；校验通过后提交企业版新版本审核。

## 生成作用流程图

每次创建 Skill 或修改源码并准备发布新版本时，Agent 必须在 push 前读取本次上传的 `SKILL.md` 及其明确引用的必要文件，直接编写一张 Mermaid flowchart。不要要求用户提供流程图。流程图是该 SkillVersion 的作用说明，不是实际执行记录。

图中应覆盖：

- 触发条件和主要输入。
- 关键执行步骤，以及影响结果的重要条件分支。
- 权限不足、契约缺失、校验失败或结果不确定时的停止、澄清或安全降级。
- 最终输出或业务副作用；写入类 Skill 还要体现确认与读回核对。

只写文档能够支持的步骤，标签保持简短，不逐段复述正文，也不编造能力。源码不足以形成可信流程图时，先完善 Skill 契约或向用户澄清，再发布；不得提交空图或占位图。

建议从 `flowchart TD` 开始，使用清晰的节点、边和条件标签表达作用流程。提交的文件必须是语法正确的 Mermaid；先让 dry-run 通过，再使用同一份文件正式发布。

将原始 Mermaid 保存为 `.mmd` 文本并通过 `--diagram-file` 传给 dry-run 和正式 push；两次必须使用同一份 Skill 源码和 Mermaid。文件可以放在 Skill 目录内或外；CLI 会把所选文件作为独立 diagram 提交，并在它位于 Skill 目录内时按规范化真实路径从包扫描中精确排除，不会忽略其他 `.mmd` 文件。也可以用 `--diagram-file -` 从标准输入读取。校验失败时修正后重新预演。正式提交结果不明时先读回确认，避免重复发布。

## 个人发布预演

确认用户要求发布个人版后，在同一应用中预演。`--dry-run` 会发送包和图供远端校验，不创建版本。先核对返回的目标、`valid`、`errors`、`warnings` 和流程图校验结果。通过下节检查后，使用相同输入去掉 `--dry-run` 正式提交。

```bash
lovrabet skill push --scope personal --dir .agents/skills/<skillCode> --diagram-file ./<skillCode>.mmd --dry-run --format compress
```

## 发布扫描告警

personal `skill push --dry-run` 会用 `visibility=PRIVATE` 调用 SkillHub publish validate，提前返回正式发布会遇到的 errors 和 warnings。errors 始终阻断；正式 push 遇到 warnings 时会展示告警并停止。CLI 不根据 warning 文案自行分类。

发布扫描告警是打包反馈，不是修改业务 Skill 的授权。不要为了通过扫描删除、替换或改写业务 Skill 中的标识、映射、路径、规则、scripts 或 references。先确认告警内容：

- 真实问题（例如明文凭证、违规扩展名或内容格式不匹配）：停止发布，在授权范围内修复后重新预演；涉及凭证泄露时通知凭证持有人轮换。
- 仅当人工复核确认剩余告警均为误报后，personal 和 company 才可在正式提交时加 `--confirm-warnings`，提交未经改写的同一份包和图。无告警时省略该选项。应用、范围、版本、内容、图或告警有变化时重新预演和复核。

CLI 不自动创建脱敏包，也不自动改写源 Skill。

## 发布公司级版本

经明确授权后先预演。核对 `NAMESPACE_ONLY`、包和图的校验结果，并按[发布扫描告警](#发布扫描告警)处理。通过后使用同一命令去掉 `--dry-run` 提交审核。

```bash
lovrabet skill validate --dir .agents/skills/<skillCode> --strict
lovrabet skill push --scope company --dir .agents/skills/<skillCode> --diagram-file ./<skillCode>.mmd --dry-run --format compress
```

`push --scope company` 使用 SkillHub `NAMESPACE_ONLY` 可见性把 Skill 包与 Mermaid 一起提交审核。命令成功只表示带图的新版本已提交 review；审核通过前不要声称该版本已对所有成员生效。需要本机 Agent 使用生效版本时，审核后再执行 `lovrabet skill install --code <skillCode>`。

## 内容要求

- `SKILL.md` 面向未来 Agent，使用精简 Markdown。
- 正文写可执行流程、命令、边界和输出要求。
- 不引用 RuntimeAgent 原生 `skill_load`、`skill_update`，也不要把不存在的 pull 类 Skill 操作写成 `lovrabet` 命令。
- 不把明文凭证、cookie、AK、用户私有路径写入 Skill。
- 不把临时调试记录、变更日志或面向人的安装说明放入 `SKILL.md`。

## 发布后检查

先看提交回执。若 `alreadyPublished=true` 且 `contentIdentical=true`，只报告内容相同，不能声称新增版本、提交了新审核或更新了图。个人版按应用、稳定 ID、范围与版本核对远端记录。公司版区分提交审核和审核生效。本地链接另行核对，查看项目链接时加 `--project`。

```bash
lovrabet skill list --scope all --format compress
lovrabet skill list --local --scope all --format compress
```

命令失败时报告 CLI 错误和当前 appCode，不声称已保存。

## 指标报告 Skill 的引用与证据

一次报告不强制创建业务 Skill。用户明确要求保存复用时，先核对已有 Skill 是否满足，按任务适用范围复用或调整；稳定企业规则留在企业资产中，不复制到通用报告 Skill。由 Agent 整理规则与最简触发示例，不要求运营编写技术 Prompt；发布范围仍按用户授权确认。

报告 Skill 引用指标所属应用、稳定指标名与业务任务规则，执行时读取云端当前定义，不复制指标定义或计算实现。周期、对象、收件人等本次变量由任务提供；稳定的报告结构与规则由 Skill 承载。正文保留实际统计范围、单位、生成时间，以及来源确实提供的数据截止信息；缺失水位或版本时不补造完整性或历史重放承诺。

取数、生成产物、对外投递分别检查成功证据。数值或 HTML 已生成不代表已发送，任务完成状态也不自动构成投递回执。发送需要已有业务授权和可用投递能力；未知结果先核查，不通过重复运行整个报告流程重发。
