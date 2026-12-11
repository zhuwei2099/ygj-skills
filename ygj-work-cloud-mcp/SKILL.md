---
name: ygj-work-cloud-mcp
description: 通过 ygj-work-cloud-mcp 接口读写工作云数据，覆盖应用、部门、法人主体、人员与人员所属部门、模型（表单/流程）、权限视图、模型记录（列表/详情/字段变更历史/回收站）、关联表单组件候选记录、Excel 导入模板与任务结果、导入错误明细、数据归档记录、条件计算任务，另含 10 支写工具（保存记录 / 批量改字段 / 单条与批量删除 / 回收站恢复 / 发起流程 / 条件计算重算 / 关联表单批量重建 / 提交 Excel 导入 / 上传业务文件）。当用户提到工作云、工作云应用、表单模型、流程模型、权限视图、模型记录、表单数据、删除记录、恢复记录、新增或修改记录、发起流程、导入记录、导入模板、导入错误明细、归档记录、条件计算、字段变更历史、上传附件、部门、人员、法人主体等操作时使用本技能。
version: 2026.12.11.1
---

# ygj-work-cloud-mcp 接口

通过 `ygj-work-cloud-mcp` 这个工作云 MCP，从「接通」用到「取到数据」，必要时按纪律写入。

**环境：生产** `https://api-chishu.lifesega.com/v1/mcp`｜**共 31 个工具**（2026-12-11 复核 `tools/list`；工具集与 2026-11-27 基线一致）｜其中 **21 个只读查询**、**10 个写工具**（保存 / 改字段 / 删除 ×2 / 恢复 / 发起流程 / 重算 / 重建 / 提交 Excel 导入 / 上传业务文件）。

> ⚠️ **接口标签说明**：服务端 `tools/list` **不返回标签字段**（工具定义只有 `name` / `title` / `description` / `inputSchema` / `outputSchema`）。当前凭据可见的 31 个工具全部以 `work_` 开头，即「工作云」这一组；若需要其他标签的接口，必须换用被授权到对应标签的 MCP 账号。
>
> ✅ **运行时实测**（2026-11-27）：`work_apps_list`、`work_departments_search`、`work_legal_entities_search`、`work_users_departments_list`、`work_models_list`、`work_models_views`、`work_models_form_info`、`work_models_flow_from_info`、`work_models_components`、`work_models_records_search`、`work_models_records_data`、`work_models_records_changes_search`、`work_models_recycle_bin_search`、`work_models_archives_search`、`work_models_calctask_search`、`work_models_imports_list`、`work_models_imports_result`、**`work_models_imports_download_template`**、**`work_models_imports_errors`** 已真实调用并核对返回结构。其中归档 / 条件计算 / 回收站三个只读工具实测返回**空集**，只确认了分页包络，记录字段以 `outputSchema` 为准。
>
> ✅ **schema 复核**（2026-12-11）：生产 `tools/list` 仍返回 31 个名称，required、输入属性与返回形态未发现新增或下架；本次未执行有效写调用。
>
> ⚠️ **未执行**：`work_users_search`（会返回人员原始手机号、证件号，避免无必要拉取）、`work_models_components_related_records`（测试租户无关联表单组件），以及**全部 10 支写工具**（避免污染生产数据，仅核对 schema）。这些工具的运行时返回与错误文案以首次实际调用为准。
>
> 🔌 **首次加载**：先读同目录 `mcp.json` 建立连接，再进入 §A / §B。连接参数只认这个文件。

## 全局铁律

1. **能力边界优先。** 先判断问题是否在 31 个工具范围内，再选工具，不许试错式调用。**没有「处理审批（同意/驳回/转交/撤销）」接口**；能发起的只有 `work_models_process_start`。
2. **写操作是破坏性或对外可见操作，默认不执行。** 10 支写工具全部适用：① 必须用户明确要求才调用；② 调用前列出「模型 + 字段 + 记录 ID + 影响条数」让用户确认；③ 优先最小范围（单条优先于批量、指定记录优先于全量）；④ **禁止遍历列表批量删改**；⑤ 写后必须回读验证（铁律 11）。逐工具的确认要点见 §B3.7 / §B3.8 / §B3.9。
3. **不猜 ID。** `appId`、`formId`、`authGroupId`、`fieldId`、`formRecordId`、`formDataId`、`deptId` 都必须从上游工具取，不得编造、不得跨模型复用。
4. **`authGroupId` 是只读查询的权限视图闸门，不是可选装饰。** 必须来自 `work_models_views`；拿不到视图就不要查记录。（10 支写工具不收 `authGroupId`，权限由服务端按 token 判定。）MCP 工具调用也不需要、不得手工填写 `tenantId`、`Blade-TenantId` 或 `Blade-AccountId`；租户与身份由服务端从授权上下文确定。
5. **字段表述用中文 `title`，调用入参用英文 code。** 面向用户输出「商品名称」「提交时间」这类中文名，请求里仍写 `formId`、`authGroupId`。
6. **`formItems[].id` 才是字段数据键，`name` 是组件类型。** 详见 §B3.4，这是最容易读错数据的一处。
7. **隐私最小必要。** `work_users_search` 返回 `phoneNumber`（原始手机号）与 `idNumber`（证件号）；`work_models_records_data` 的 `UserPicker` 元素也可能带原始 `phoneNumber` / `idNumber`，而 `PhoneNumber` / `IdNumber` 组件本身返回**脱敏值**；`work_legal_entities_search` 返回统一社会信用代码；`work_models_imports_list` 的 `fileUrl`、`work_models_archives_search` 的 `fileUrl`、`work_models_imports_download_template` / `work_models_imports_errors` 的 `downloadUrl`、`work_files_upload` 的 `url` 都是可下载裸链。除非用户明确要，不主动整段外发。
8. **否定结论必须举证。** 「schema 声明」≠「运行时返回」；未实测的工具只能写「本次未验证」，不能写成「没有该字段」。
9. **分页形态因工具而异。** 先判返回形态再解析，见 §B3.3；对非分页工具查 `data.records` 会误报「没有数据」。
10. **错误码看文案，不只看码。** `[MCP-PARAM-001]` 是通用参数/请求码，至少包含「缺少必填字段」「未知工具」「未声明字段」「类型不符」等不同语义，判定前比对完整文案。
11. **写后必须回读。** 删除 / 恢复 / 保存 / 改字段 / 发起流程 / 重算 / 重建 / 导入 / 上传，都不能只凭 `code:200` 或 `data:true` 宣称成功，须按下表回读确认：

| 写操作 | 回读方式 |
| --- | --- |
| 删除记录 | `work_models_recycle_bin_search` 出现该记录，或 `work_models_records_search` 不再出现 |
| 恢复记录 | `work_models_records_search` 重新出现该记录 |
| 保存记录 / 改字段 | `work_models_records_data` 取该记录，核对目标字段值 |
| 发起流程 | `work_models_records_search` 看新记录与 `statusText` / `nodeName` |
| 条件计算重算 | `work_models_calctask_search` 看任务批次状态 |
| 关联表单重建 | `work_models_records_data` 看 RelatedTable 字段是否刷新 |
| Excel 导入 | `work_models_imports_result` 看到终态 `status`，有失败行再调 `work_models_imports_errors` |
| 上传文件 | 用返回的 `url` 核对可访问；要挂到记录上还需 `records_data` 确认字段已写入 |

## 路径约定

技能本体位于 `ygj-skills/ygj-work-cloud-mcp/`，正文与参考文件均用相对路径。本技能目前没有内置脚本。

- `mcp.json`：MCP 接入参数（端点、传输、OAuth 配置），首次加载与重连时读取。
- `SKILL.md`：使用说明与工具契约正文。
- `references/`：按需读取的细分规范。

### 什么时候去读 references/

| 场景 | 读什么 |
| --- | --- |
| 新增 / 修改普通表单记录，要组装 `formData`、判断某个组件的值该是什么形状（日期格式、数组还是 JSON 字符串、哪些值会被忽略） | [references/ygj-work-cloud-component-specification.md](references/ygj-work-cloud-component-specification.md)（逐组件提交格式、完整示例、服务端业务规则、写入检查清单） |

## 第一步：模式路由

| 用户意图 | 模式 | 去处 |
| --- | --- | --- |
| 接入 / 安装 / 配 MCP / 换端点 / 更新凭据 | **A 接入** | §A |
| 查应用、部门、人员、法人主体、模型、记录、导入、归档、变更历史 | **B 查询** | §B1–§B3 |
| 删除 / 恢复 / 新增 / 修改记录 / 发起流程 / 重算 / 重建 / 批量导入 / 上传文件 | **B 写操作（需确认）** | §B2 五、六、七 + §B3.7 / §B3.8 / §B3.9 |

## §A 模式：接入

### A1 连接参数

**接入参数统一放在同目录 [mcp.json](mcp.json)，这是唯一来源。** 首次加载本技能、需要建立连接时，先读取该文件，不要从本正文或对话里另抄一份；换端点、换账号只改 `mcp.json`。

| 项 | 值 |
| --- | --- |
| 端点 | `https://api-chishu.lifesega.com/v1/mcp` |
| 传输 | `streamable-http`，`protocolVersion: 2024-11-05` |
| 鉴权 | OAuth2 `client_credentials`（`client_secret_basic`） |
| Token 端点 | `https://api-chishu.lifesega.com/oauth2/token` |
| Scope / Resource | `mcp.invoke` / `https://api-chishu.lifesega.com/v1/mcp` |
| Token 有效期 | 900 秒，不返回 refresh_token |

首次加载时按以下顺序解析凭据，**填进 `mcp.json` 的 `clientId` / `clientSecret` 后立即校验 JSON 语法**：

1. 环境变量 `YGJ_WORK_CLOUD_APP_KEY` / `YGJ_WORK_CLOUD_APP_SECRET`；
2. 本机凭据文件 `~/.config/ygj-work-cloud-mcp-credentials.json`（`{"appKey":"…","appSecret":"…"}`）；
3. 都取不到就向用户索取，**不要编造**。

凭据只落本机凭据文件或环境变量，**不写进受版本控制的配置文件、不回显到对话**。Claude Code 这类不支持 client_credentials 直连的客户端，需走本地 stdio 桥接（换 token、过期前刷新、401 重试）。一次只接一个 Agent。

## §B 模式：业务查询与写入

### B1 先判能力边界

| 用户问的是 | 能否回答 | 怎么做 |
| --- | --- | --- |
| 我能访问哪些应用 / 应用分组 | ✅ | `work_apps_list`（无参） |
| 部门结构 / 某部门下有哪些部门 | ✅ | `work_departments_search`（`deptId` 传 `0` 查顶级） |
| 人员列表 / 某人属于哪个部门 | ✅ | 列表用 `work_users_search`；某人所属部门用 `work_users_departments_list` |
| 可访问法人主体清单 | ✅ | `work_legal_entities_search` |
| 某应用下有哪些模型（表单/流程） | ✅ | `work_models_list`（必填 `appId`） |
| 某模型有哪些权限视图（可读范围） | ✅ | `work_models_views`（必填 `formId`） |
| 某模型的字段结构 / 组件配置 | ✅ | 普通表单 `work_models_form_info`；流程模型 `work_models_flow_from_info`；只要组件清单用 `work_models_components` |
| 某模型某视图下的记录列表 / 按字段筛选 / 排序 / 分页 | ✅ | `work_models_records_search`（必填 `formId` + `authGroupId`） |
| 某条记录的完整表单数据 | ✅ | `work_models_records_data`（必填 `formId` + `authGroupId` + `formRecordId`） |
| 某条记录（或某字段）的变更历史 | ✅ | `work_models_records_changes_search`（必填 `formId` + `formDataId`） |
| 回收站里有哪些已删记录 | ✅ | `work_models_recycle_bin_search`（必填 `formId` + `authGroupId`） |
| Excel 导入任务清单 / 某次导入的结果 | ✅ | `work_models_imports_list` / `work_models_imports_result` |
| 下载某模型的 Excel 导入模板 | ✅ | `work_models_imports_download_template`（必填 `formId`），返回临时下载信息，文件保留 1 天 |
| 某次导入失败在哪几行、为什么失败 | ✅ | `work_models_imports_errors`（必填 `formId` + `importRecordId`），返回错误明细 Excel 的临时下载信息 |
| 数据归档记录（谁在什么时候归档过什么） | ✅ | `work_models_archives_search`（必填 `formId`） |
| 条件计算任务的执行状态 | ✅ | `work_models_calctask_search`（必填 `formId`） |
| 关联表单组件的候选记录（选关联数据时下拉用什么） | ✅ | `work_models_components_related_records`（必填 `formId` + `fieldId`） |
| 流程审批状态 / 当前节点 / 处理人 | ✅（只读） | 记录在 `work_models_records_search` 返回的 `statusText` / `nodeName` / `approveUsers` / `bussinessStatus` / `endActId` / `endTime` 字段里；**没有独立的审批查询工具** |
| 新增 / 修改普通表单记录 | ⚠️ 可写 | `work_models_records_save`，见 §B3.8 |
| 批量改某字段（清空 / 写固定值） | ⚠️ 可写 | `work_models_records_fielddata_update`，见 §B3.8 |
| 删除记录 / 恢复回收站记录 | ⚠️ 可写 | 见 §B3.7 |
| 发起审批流程 | ⚠️ 可写 | `work_models_process_start`，见 §B3.8 |
| 条件计算重算 / 关联表单批量重建 | ⚠️ 可写 | `work_models_calctask_recalculate` / `work_models_records_relatedfields_rebuild`，见 §B3.8 |
| Excel 批量导入记录 | ⚠️ 可写 | `work_models_imports`（必填 `formId` + `file`；流程模型另需 `deptId`），见 §B3.9 |
| 上传附件 / 图片到表单组件 | ⚠️ 可写 | `work_files_upload`（必填 `isImg` + `file`），见 §B3.9 |
| 审批处理（同意 / 驳回 / 转交 / 撤销）、流程设计、模型建模 | ❌ | 无对应工具，只能如实说明不具备该能力 |

### B2 工具速查（31 个）

参数名以代码标注，**调用时一律用英文字段名**；命名统一为 `work_<域>_<动作>`。

| 分组 | 工具数 | 入口参数 | 返回形态 |
| --- | --- | --- | --- |
| 一、组织与身份 | 5 | 无必填或简单条件 | 分组 / 列表 / 分页 / 裸数组 |
| 二、模型元数据 | 5 | `appId` / `formId` | 仅 records / 裸数组 / 单对象 |
| 三、记录读取 | 5 | `formId` + `authGroupId`（+ 记录 ID） | 分页对象 / 单对象 / 对象映射 |
| 四、运行与归档查询 | 6 | `formId`（+ `importRecordId`） | 分页对象 / 单对象 |
| 五、记录写入 | 6 | `formId` + 数据 | 布尔 / 字符串 ID |
| 六、数据维护任务 | 2 | `formId` + 字段 / 记录 ID | 布尔 / 批次号字符串 |
| 七、文件与批量导入 | 2 | 模型 ID + 文件对象 | 字符串 ID / 单对象 |
| **合计** | **31** | — | **21 只读 + 10 写** |

#### 一、组织与身份（5）

| 工具 | 必要参数 | 说明 |
| --- | --- | --- |
| `work_apps_list` | 无 | 当前用户可访问应用，按分组返回。`data.groups[]` → `{groupId, groupName, items[]}`；`items[]` → `{appId, groupId, appName, logo, admin}`。`admin` 表示当前用户是否该应用管理员。**不分页** |
| `work_departments_search` | 无（`deptId` 传 `0` 查顶级） | 部门展开。可选：`deptId`（要展开的部门）、`permPid` + `level`（指定层级起点与深度）、`ssd`（`0` 当前部门 / `1` 上下级关联部门，默认 `0`）、`deptName`（模糊）。`data.items[]` → `{id, name, status, leader, parent_id}`，`status` 为 `0` 启用 / `1` 禁用。**不分页**（单次上限 1000） |
| `work_legal_entities_search` | 无 | 可访问法人主体。可选：`name`（企业名模糊）、`uscc`（纳税号模糊）、`current`、`size`（上限 500）。分页对象 `data.records[]` → `{id, name, uscc}` + `total/size/current/pages` |
| `work_users_search` | 无 | 人员列表。可选：`deptId`（含兼任部门）、`keyword`（手机号 / 全拼 / 拼音首字母模糊）、`status`（`0` 正常 / `1` 离职，默认在职）、`current`、`size`（上限 500）。分页对象 `data.records[]` → `id/name/isLeader/avatar/sex/selected/mainDeptId/mainDeptName/phone/phoneNumber/idNumber/jobNumber/status`。⚠️ `phoneNumber` 是原始手机号、`idNumber` 是证件号，按铁律 7 最小化使用 |
| `work_users_departments_list` | 无 | 指定人员所属的**启用部门**及主部门标记。可选 `userId`（省略时取当前登录用户）。`data` 是**裸数组** → `[{id, name, isMainDept}]`，`isMainDept`：`0` 否 / `1` 是。**不分页**（上限 1000）。查「某人属于哪个部门」或取 `deptId` 时优先用它，比翻 `work_departments_search` 树快 |

#### 二、模型元数据（5）

| 工具 | 必要参数 | 说明 |
| --- | --- | --- |
| `work_models_list` | 应用 ID（`appId`） | 某应用下当前用户可访问的模型。可选：`keyword`（模型名模糊）、`types`（字符串数组，`form` 普通表单 / `flow` 流程模型）。`data.records[]` → `{formId, appId, groupId, formName, type, processDefId}`；**只有 records、没有 total/分页**，一次全量返回 |
| `work_models_views` | 模型 ID（`formId`） | 该模型的**权限视图**。`data` 就是**裸数组** → `{id, name, dataAuthType, dataPerm}`。`dataAuthType`：`0` 全部 / `1` 本人 / `9` 自定义。**默认视图的 `id` 可能是 `"0"`**（实测） |
| `work_models_form_info` | 模型 ID（`formId`） | **普通表单**的完整配置。`data` 单对象：`appId/groupId/formId/formName/type/version/formItems[]/formConfig/settings/businessKey/logo/curt`。`settings` 是 JSON 字符串，`formConfig` 是对象 |
| `work_models_flow_from_info` | 模型 ID（`formId`） | **流程模型**的表单与流程信息。`data` 单对象：`appId/formId/processDefId/isStop/formName/logo/formItems[]/formConfig/process/curt`（另有 `version/groupId/type/settings/businessKey`）。`process` 是流程树对象（`id/type/name/props/children`） |
| `work_models_components` | 模型 ID（`formId`） | 模型实际使用的组件清单。`data` 单对象：`formId/formName/type/modelVersion/formItems[]`；`formItems[]` → `{id, icon, name, props, title, value, key, valueType, perm}`。`perm`：`E` 编辑 / `R` 只读 / `H` 隐藏 |

> `work_models_form_info` 与 `work_models_flow_from_info` 返回结构接近，但入口不同：**普通表单用前者、流程模型用后者**。不确定类型时先用 `work_models_list` 看 `type`。

#### 三、记录读取（5）

| 工具 | 必要参数 | 说明 |
| --- | --- | --- |
| `work_models_records_search` | `formId`、`authGroupId` | 查询指定视图下的记录列表。可选：`keyword` + `keywordFields[]`、`propsLogic`（`1` AND / `2` OR）、`fieldProps[]`（见 §B3.5）、`orders[]`（`{fieldId, order}`，`0` 升序 / `1` 降序）、`current`、`size`、`sort[]`（游标续页）。分页对象 `data.records[]`，见 §B3.3 |
| `work_models_records_data` | `formId`、`authGroupId`、`formRecordId` | 单条记录完整数据。可选 `schemaVersionMode`：`CURRENT`（按模型最新版本，默认）/ `RECORD`（按记录保存时的版本）。`data` 单对象：模型元信息 + `formDataId` + `formData` + `staterUser`。⚠️ 字段名是服务端的 `staterUser`（拼写如此），表示提交人 `{id, name, empty}` |
| `work_models_records_changes_search` | `formId`、`formDataId`（主记录 ID） | 记录及指定字段的**变更历史**。可选 `fieldId`（省略/null/空白表示不按字段过滤）。`data` 是**对象映射**：键为 `"<变更时间>--<操作人ID>"`，值为数组 `[{id, oldValue?, newValue}]`，⚠️ 数组里的 `id` 是**字段 ID，不是日志 ID**（实测键形如 `2026-11-26 20:49:00.000--1`） |
| `work_models_recycle_bin_search` | `formId`、`authGroupId` | 回收站记录列表。筛选 / 排序 / 续页参数与 `records_search` 一致（`keyword` / `keywordFields` / `propsLogic` / `fieldProps` / `orders` / `current` / `size` / `sort`）。记录结构同 `records_search`，`isDeleted` 为 `"1"`。**仅普通表单** |
| `work_models_components_related_records` | `formId`、`fieldId`（关联表单组件的字段 ID） | 关联表单组件在选择数据时的候选记录。可选参数与 `records_search` 基本一致（`keyword` / `keywordFields` / `propsLogic` / `fieldProps` / `current` / `size` / `sort`）。返回分页对象，记录结构同 `records_search`。`fieldId` 必须是 `props.relatedForm.isRelatedForm = true` 的组件 |

> `work_models_records_search` 返回的 `records[].id` 就是**主记录 ID**：它既是 `records_data` 的 `formRecordId`，也是 `changes_search` 的 `formDataId`。实测记录字段：`formDatas[]`、`id`、`createUserName`、`createTime`、`updateUserName`、`updateTime`、`statusText`、`nodeName`、`approveUsers`、`tenantId`、`defId`、`instanceId`、`version`、`createUser`、`createDepartment`、`isDeleted`、`endActId`、`bussinessStatus`、`nodeId`、`endTime`、`sort`、`sourceRecord`。

#### 四、运行与归档查询（6）

| 工具 | 必要参数 | 说明 |
| --- | --- | --- |
| `work_models_imports_list` | `formId` | Excel 导入任务清单，按上传时间倒序。可选：`status`（`0` 处理中 / `1` 成功 / `2` 数据校验失败 / `3` 系统处理异常）、`fileName`（包含匹配）、`startDate`、`endDate`（`yyyy-MM-dd`）、`current`、`size`（1–100）。分页对象 `data.records[]` → `{importRecordId, formId, version, fileName, fileUrl, status, successCount, failCount, errorMsg, createUser, createTime, updateTime}` |
| `work_models_imports_result` | `formId`、`importRecordId` | 某次导入的处理结果。`data` 单对象：`{status, imporecordId, successCount, failCount, errorMsg}`。⚠️ 字段名是服务端的 `imporecordId`（拼写如此）。⚠️ `status = 2` 时 `successCount` 只表示**校验通过行数，不代表已写入** |
| `work_models_imports_download_template` | `formId` | 该模型的 Excel 导入模板临时文件信息，普通表单与流程模型都支持，需具备该模型的导入权限。`data` 单对象：`{fileName, fileType, fileSize, downloadUrl, retentionDays}`；实测 `fileName` 形如 `A商品-导入模板.xlsx`、`fileType` 不含点号、`fileSize` 是**字节数字符串**、`retentionDays = 1`。⚠️ `downloadUrl` 是裸链，按铁律 7 最小必要使用 |
| `work_models_imports_errors` | `formId`、`importRecordId` | 某次导入**失败行及错误原因**的 Excel 明细，参数与 `imports_result` 一致。`data` 单对象结构同 `imports_download_template`（`fileName` 实测形如 `错误日志-<importRecordId>.xlsx`，`retentionDays = 1`）。⚠️ 只有存在失败行时才有意义；`status = 1`（全部成功）时通常无需调用 |
| `work_models_archives_search` | `formId` | 数据归档记录，按归档时间倒序。可选：`createUserName`（姓名包含匹配）、`createUser`（归档人 ID）、`startDate`、`endDate`（`yyyy-MM-dd`）、`current`、`size`。分页对象 `data.records[]` → `{id, tenantId, formId, formName, type, archiveCondition, archiveField, attachId, fileUrl, createUser, createUserName, createTime}`；`type`：`1` Excel 文件。`archiveCondition` / `archiveField` 是 JSON 字符串。**普通表单与流程模型都支持** |
| `work_models_calctask_search` | `formId` | 条件计算任务列表，按创建时间倒序。可选：`batchNo`（模糊）、`fieldName`（模糊）、`status`（`0` 待执行 / `1` 执行中 / `2` 成功 / `3` 失败，省略查全部）、`startDate`、`endDate`、`current`、`size`。分页对象 `data.records[]` → `{id, batchNo, formRecordId, formAbstracts[], fieldId, fieldName, oldValue, newValue, status, statusName, createUserName, startTime, endTime, errorMsg, createTime}` |

#### 五、记录写入（6，写操作）

| 工具 | 必要参数 | 说明 |
| --- | --- | --- |
| `work_models_records_save` | `formId`、`formData` | 新增或修改**普通表单**记录，按组件原始值格式提交。`formDataId` 传已有主记录 ID 时**修改**；省略 / null / 空字符串时**新增**。`data` 返回保存后的记录 ID（字符串）。**不支持流程模型** |
| `work_models_records_fielddata_update` | `formId`、`fieldId`、`formRecordIds[]` | 批量修改指定字段。`type`：`0` 清空 / `1` 写入固定值；写值时传 `fieldValue`（按组件格式）。单次最多 **1000** 条记录。`data` 返回布尔。**仅普通表单** |
| `work_models_process_start` | `formId`、`deptId`、`formData` | 发起审批流程，**仅流程模型**。`deptId` 必须是当前账号所属的发起部门（可用 `work_users_departments_list` 取）；`processUsers` 按流程节点 ID 传自选人员数组（`{id, type: user/dept, name?, avatar?, sex?}`），无自选项时传空对象或省略。`data` 返回字符串（推测为流程实例标识，未实测） |
| `work_models_records_delete` | `formId`、`id` | 删除单条**普通表单主记录**，`data` 返回布尔 |
| `work_models_records_batch_delete` | `formId`、`ids[]` | 批量删除，`data` 返回布尔。**禁止遍历列表自动批量删** |
| `work_models_records_restore` | `formId`、`formRecordIds[]` | 从回收站恢复，单次最多 **1000** 条，`data` 返回布尔。**仅普通表单** |

> 删除与恢复的 schema 均写明作用于「普通表单主记录」；**流程模型记录的删除 / 恢复行为未实测**，不得假定可用。删除不可逆（恢复需从回收站走），执行纪律见铁律 2 与 §B3.7。

#### 六、数据维护任务（2，写操作）

| 工具 | 必要参数 | 说明 |
| --- | --- | --- |
| `work_models_calctask_recalculate` | `formId`、`fieldIds[]`、`formRecordIds[]` | 对指定记录的**条件计算组件**提交异步重算任务，`data` 返回任务批次号（字符串）。批量重算会覆盖这些字段的既有计算值，执行前须说明范围，执行后用 `work_models_calctask_search` 按 `batchNo` 回读 |
| `work_models_records_relatedfields_rebuild` | `formId`、`fieldId` | 模型配置变更后，对存量记录的 **RelatedTable 组件**批量刷新展示数据。`formRecordIds` 省略 / null / 空数组 = **全量刷新**。`data` 返回布尔。全量场景属于高危批量写，必须显式确认 |

#### 七、文件与批量导入（2，写操作）

| 工具 | 必要参数 | 说明 |
| --- | --- | --- |
| `work_models_imports` | `formId`、`file` | 上传 Excel 并**异步批量导入**普通或流程模型记录，`data` 返回导入记录 ID（字符串）。流程模型必填 `deptId`（发起人部门，从 `work_users_departments_list` 取）。返回的 ID 接着交给 `work_models_imports_result` / `work_models_imports_errors` 跟进。**未实测** |
| `work_files_upload` | `isImg`、`file` | 上传附件 / 图片到对象存储，供表单组件引用，`data` 返回 `{id, name, size, isImage, url}`。`isImg`：`true` 只接受图片（按**内容**识别，非图片直接拒绝）/ `false` 允许普通文件。⚠️ `size` 在 `outputSchema` 里的描述写成了「每页条数 / 分页数量」，是服务端从分页响应复制来的文案错误，语义应是文件体积。`url` 与 `id` 是文件访问标识，按铁律 7 最小必要使用。**未实测** |

> 两个工具的 `file` 都是**文件对象**，不是 multipart 直传：`{fileName, contentType?, contentBase64}`。`fileName` ≤ 255 字符且不含目录；`contentType` 缺省 `application/octet-stream`；`contentBase64` 是**标准 Base64、不带 `data:` 前缀、不接受空文件**；**总内容 ≤ 5MB**（`contentBase64` 的 `maxLength` 是 6990508）。执行器负责把它转成 multipart 分段。

### B3 取数范围与调用硬约束

#### 1. 标准取数链路

```text
work_apps_list
  → 取 appId
work_models_list(appId)
  → 取 formId 与 type
work_models_views(formId)
  → 取 authGroupId（视图 id）
work_models_records_search(formId, authGroupId)
  → 取记录 id 与 formDatas
work_models_records_data(formId, authGroupId, formRecordId)
  → 取 formData 完整值
```

查字段结构在中间插入：普通表单 `work_models_form_info`，流程模型 `work_models_flow_from_info`，组件清单 `work_models_components`。查变更历史接在记录之后：`work_models_records_changes_search(formId, formDataId = 记录 id)`。

Excel 导入链路（下载模板 → 提交 → 跟进结果/错误）：

```text
work_models_imports_download_template(formId)
  → 取 downloadUrl 拿模板（保留 1 天）
work_models_imports(formId, file[, deptId])
  → 取导入记录 ID
work_models_imports_result(formId, importRecordId)
  → 取 status / successCount / failCount
work_models_imports_errors(formId, importRecordId)
  → 有失败行时取错误明细 Excel 的 downloadUrl
```

写操作链路（全部需要用户确认）：

```text
新增：records_search 定位范围内记录 → records_save(formId, formData) → records_data 回读
修改：records_search 取 id → records_save(formId, formDataId, formData) → records_data 回读
改字段：records_search 取 id[] → fielddata_update(formId, fieldId, formRecordIds, type, fieldValue) → records_data 回读
发起：flow_from_info 取必填项与节点 → process_start(formId, deptId, formData, processUsers) → records_search 看 statusText
删除：records_search 取 id → records_delete(formId, id) → recycle_bin_search 回读
```

#### 2. 权限视图与范围

- `authGroupId` **只能**来自 `work_models_views`，不要手工填 `0` 以外的猜测值。
- **默认视图实测 `id = "0"`、`dataAuthType = 0`（全部）**；是否真的返回全部数据仍以服务端权限为准。
- `dataAuthType`：`0` 全部 / `1` 本人 / `9` 自定义。用户问「为什么只看到自己的数据」时，先看视图的 `dataAuthType`。
- 视图返回的 `dataPerm` 是动作权限 JSON 字符串，**只用于解释可读/可写范围，不替代服务端鉴权**。实测动作键包含：`read`、`create`、`update`、`delete`、`import`、`export`、`batch_update`、`data_recycle`、`update_related_table`、`cond_calc_task_list`、`cond_calc_recalculate`、`snapshot`、`snapshot_read`、`view_flow`；可据此预判该视图下哪些写动作可能被允许（`create` ↔ `records_save` 新增、`batch_update` ↔ `fielddata_update`、`data_recycle` ↔ `restore`、`update_related_table` ↔ `relatedfields_rebuild`、`cond_calc_recalculate` ↔ `calctask_recalculate`）。真正是否放行仍以调用结果为准。

#### 3. 分页与返回形态

**先判返回形态，再解析。**

| 形态 | 判定方法 | 工具 |
| --- | --- | --- |
| 分页对象 | `data.records` + `data.total` | `work_legal_entities_search`、`work_users_search`、`work_models_records_search`、`work_models_components_related_records`、`work_models_recycle_bin_search`、`work_models_imports_list`、`work_models_archives_search`、`work_models_calctask_search` |
| 裸数组 | `data` 本身就是数组 | `work_models_views`、`work_users_departments_list` |
| 单对象 | `data` 是对象 | `work_models_form_info`、`work_models_flow_from_info`、`work_models_components`、`work_models_records_data`、`work_models_imports_result`、`work_models_imports_download_template`、`work_models_imports_errors`、`work_files_upload` |
| 对象映射 | `data` 是 `"时间--人员ID"` → 数组 | `work_models_records_changes_search` |
| 分组对象 | `data.groups[]` | `work_apps_list` |
| 列表对象 | `data.items[]` | `work_departments_search` |
| 仅 records | `data.records`，**无 total / 无分页** | `work_models_list` |
| 布尔 | `data: true/false` | `records_delete`、`records_batch_delete`、`records_fielddata_update`、`records_restore`、`records_relatedfields_rebuild` |
| 字符串 | `data` 是字符串 | `records_save`（记录 ID）、`calctask_recalculate`（批次号）、`imports`（导入记录 ID）、`process_start`（未实测） |

分页工具的 `size` 上限：`work_legal_entities_search` / `work_users_search` 为 **500**；`work_models_imports_list` 为 **100**；其余记录类查询 schema 未声明上限，按服务端返回为准（实测默认 20）。`current` 从 **1** 开始。

#### 4. 字段数据键映射（最容易读错的一处）

- `formItems[].id`（如 `field7902010762500`）**才是** `formData` 对象里的键。
- `formItems[].name` 是**组件类型**（如 `TextInput`、`DateTime`、`AmountInput`），**不是**数据键，也不是字段中文名。
- 字段中文名看 `formItems[].title`；可读性/编辑性看 `perm`（`E`/`R`/`H`）。
- 记录列表 `records[].formDatas[]` 每项：`{id（字段ID）, name（组件类型）, title（中文字段名）, valueType, fieldValue, format, max, relatedFormName}`。**展示用 `title`，与字段定义对齐用 `id`。** ⚠️ 它是**展示形态**：数值被字符串化，`TableList` 返回嵌套元数据数组、`RelatedTable` 返回对象，**不能整段回写保存**。
- `work_models_records_data.data.formData` 是**对象**：`{ "<字段id>": <值> }`。实测**标量值一律是字符串**（`Number` 组件返回 `"0.00"`、`Date` 组件返回 `"2026-06-09 00:00"`），只有多值 / 结构化组件返回数组或对象；`valueType` 只表示语义类型，**不代表 JSON 运行时类型**。回写前需按组件格式转换（`Number` 组件转数字、`RelatedTable` 转字符串）。
- 查询只返回**有值**的字段，空字段不出现（不是 `null`）；不能据此判断「字段被清空」。
- `PhoneNumber` / `IdNumber` 在查询结果中是**脱敏值**（如 `"131****1206"`），**不要整包回写**，否则会把脱敏值固化进记录。
- `valueType` 可能缺失（实测 `LegalPicker` 组件就没有 `valueType`），不要假定每个组件都有。
- 查询与保存的完整逐组件对照见 [references/ygj-work-cloud-component-specification.md](references/ygj-work-cloud-component-specification.md)「通用：保存与查询的差异」及各自的组件章节（每个组件均含「提交报文」与「查询结果报文」）。
- `work_models_records_changes_search` 返回的 `oldValue` / `newValue` 是**字符串化的存储值**（实测形如 `"0.00"` → `"444.00"`），展示时按对应字段的 `valueType` 还原，不要直接当数值运算。

#### 5. 字段筛选 `fieldProps`

每个筛选项：`{ fieldId, rule, textValue?, numberValue?, textValues?, numberValues? }`。

| 部分 | 含义 |
| --- | --- |
| `fieldId` | 参与筛选的组件或固定字段 ID（来自 `formItems[].id`） |
| `rule` | `1` 等于 / `2` 包含 / `3` 等于任意一个 / `4` 大于等于 / `5` 大于 / `6` 小于等于 / `7` 小于 / `8` 选择范围 / `9` 动态日期范围 / `10` 不包含 / `11` 不等于 / `12` 为空 / `13` 不为空 |
| `textValue` | 单个文本、选项、标识或日期时间 |
| `numberValue` | 比较数值或动态条件编码 |
| `textValues` | 多选内容或日期时间区间 |
| `numberValues` | 数值区间上下界 |

`propsLogic`：`1` = 所有条件都满足（AND），`2` = 任一满足（OR）。

#### 6. 游标续页 `sort`

- 首屏不传 `sort`（回收站工具可传空数组）。
- 取上一页**最后一条记录的 `sort` 数组**原样传入下一页（每项 `{value, kind}`，`kind` 可为 `Double` / `Long` / `Boolean` / `String` / `Null`）。
- `current` / `size` 页码分页与 `sort` 游标是两套机制；**不要混用**，深度翻页优先用游标。
- 子项 `kind` 当前不支持 `Any`。

#### 7. 删除与恢复执行纪律

1. 用户明确要求删除 / 恢复，且能说出要处理哪些记录。
2. 用 `work_models_records_search`（恢复场景用 `work_models_recycle_bin_search`）定位记录，列出「模型名 + 记录 ID + 一两个可辨识字段（如 `title`/提交人/提交时间）」给用户确认。
3. 确认范围是**普通表单主记录**；流程模型记录先说明未验证。
4. 单条用 `work_models_records_delete`；只有用户明确给多条 ID 时才用 `work_models_records_batch_delete` / `work_models_records_restore`。
5. 删除后重新 `work_models_records_search` 回读，确认记录数减少且目标 ID 不再出现；**回读不到才算成功**。恢复后确认记录重新出现在 `records_search` 结果里。

#### 8. 写入执行纪律（保存 / 改字段 / 发起流程 / 重算 / 重建）

1. **先确认再写**：模型 `formName`、`formId`、字段中文 `title` 与 `fieldId`、目标记录 `id`、影响条数，缺一不可。
2. **保存记录**：先 `work_models_form_info` 取 `formItems[]`，按 `id` 组 `formData`，只提交明确要改的字段；修改时必须带上真实 `formDataId`（来自 `records_search` 的 `id`），**不要用空值试探**。仅普通表单，流程模型要发起请走 `process_start`。**逐组件的值格式（日期按 `props.format`、单选也传数组、`RelatedTable` 传 JSON 字符串、计算组件提交值被忽略、`SignPanel` 不可写）见 [references/ygj-work-cloud-component-specification.md](references/ygj-work-cloud-component-specification.md)。**
3. **批量改字段**：明确 `type`（`0` 清空 / `1` 写固定值）与 `fieldValue`；`type = 0` 是清空整列，属于高危操作。单次 ≤ 1000 条，超出拆批并逐批回读。
4. **发起流程**：先用 `work_models_flow_from_info` 确认必填字段与流程节点，`deptId` 从 `work_users_departments_list` 取本人所属部门；节点自选人员按 `processUsers[nodeId] = [{id, type}]` 传。发起后立刻回读 `statusText` / `nodeName`，把「已提交、当前停在哪个节点」讲清楚。审批处理（同意/驳回）不具备能力。
5. **条件计算重算**：说明将重算哪些字段、哪些记录；`fieldIds` 只能是条件计算组件，`formRecordIds` 必须具体。提交后用返回的批次号 `batchNo` 调 `work_models_calctask_search` 跟进，状态 `3` 时把 `errorMsg` 原样反馈。
6. **关联表单重建**：`formRecordIds` 留空即全量，必须由用户显式确认「全量刷新」；只刷新指定记录时逐条列出。
7. **每次写完都必须回读**（铁律 11），不得以 `data: true` 作为成功结论。

#### 9. 导入与文件上传执行纪律（`work_models_imports` / `work_files_upload`）

1. **先确认再写**：模型 `formName`、`formId`、文件名、行数、将写入的字段范围，缺一不可。流程模型导入还要确认发起人部门 `deptId`。
2. **导入前先拿模板对列**：用 `work_models_imports_download_template` 取该模型模板，确保列名与 `formItems[].title` 一致；**不要自造表头**。模板文件只保留 1 天，过期重新取。
3. **导入是异步的**：`work_models_imports` 返回导入记录 ID ≠ 导入完成。必须用 `work_models_imports_result` 轮询到 `status` 非 `0`（`1` 成功 / `2` 数据校验失败 / `3` 系统处理异常）。`status = 2` 时再调 `work_models_imports_errors` 取失败行明细，把错误原因原样反馈。
4. **不重复提交**：同一文件在同一模型上重复导入会重复建记录。用户重复要求时先说明这一点，并先用 `imports_list`（按 `fileName` 过滤）确认是否已有同名任务。
5. **上传文件只做引用**：`work_files_upload` 只返回 `{id, name, size, isImage, url}`，不等于已挂到记录上；要挂到表单字段，仍需 `work_models_records_save` 按该组件的格式把返回值写进 `formData`（见 §B3.4 的 `valueType`）。两者是两次写，各自的回读都要做。
6. **体积与内容**：单文件 ≤ 5MB，超限先提示用户拆分或压缩，不要反复重试。`isImg: true` 时服务端按内容识别，扩展名对不上会被拒。
7. **回读**：导入完成后用 `work_models_records_search`（或按记录 ID 调 `records_data`）确认目标记录数/字段值；上传用返回的 `url` 核对可访问性。**不得只凭 `code: 200` 宣称导入成功。**

#### 10. 错误与限流

- 成功包络：`{ code: 200, success: true, msg: "操作成功", data: ... }`，`structuredContent` 与 text 内容一致。
- 失败以 MCP `isError: true` + 纯文本错误返回，不是 JSON 包络。实测：
  - `[MCP-PARAM-001] 缺少必填字段，路径 /formId` → 少传必填参数。
  - `[MCP-PARAM-001] Unknown or unpublished Tool` → 工具名不存在 / 未发布。**必须比对完整文案**，不能只凭 `MCP-PARAM-001` 判定「工具不存在」。
- 本次未观测到 `MCP-AUTH-002`（已注册但账号未授权）；如遇到，按「需要开授权」处理，不要答复「功能没有」。
- 如遇 `MCP-LIMIT-001`，退避重试（3s / 6s / 9s）；批量取数优先串行，稳定后再考虑小幅并发。批量写（重算 / 重建 / 批量删除）不要并发。

### B4 端到端示例

#### 示例 1：查某应用下有哪些表单和流程

1. `work_apps_list` → 按 `appName` 找到目标应用，取 `appId`。
2. `work_models_list`：

   ```json
   { "appId": "…" }
   ```

3. `data.records[]` 里 `type` 为 `form` 的是普通表单、`flow` 的是流程模型；输出用 `formName`，并说明总数按数组长度统计（该工具没有 `total`）。

#### 示例 2：查某表单最近记录

1. `work_models_views`：

   ```json
   { "formId": "…" }
   ```

   → 取视图 `id` 作为 `authGroupId`（默认视图可能是 `"0"`）。

2. `work_models_records_search`：

   ```json
   { "formId": "…", "authGroupId": "…", "current": 1, "size": 20, "orders": [{ "fieldId": "字段ID", "order": 1 }] }
   ```

3. 每条记录读 `formDatas[]`：`title` 是字段中文名，`fieldValue` 是值；流程记录另有 `statusText` / `nodeName` / `approveUsers`。

#### 示例 3：查某条记录详情

1. 从示例 2 取 `records[].id`。
2. `work_models_records_data`：

   ```json
   { "formId": "…", "authGroupId": "…", "formRecordId": "…", "schemaVersionMode": "CURRENT" }
   ```

3. `data.formData` 按**字段 ID** 取值；用 `work_models_components`（或 `form_info`）的 `formItems[].id → title` 映射翻译成中文，再输出。

#### 示例 4：查某条记录的字段变更历史

1. 从 `records_search` 取记录 `id`。
2. `work_models_records_changes_search`：

   ```json
   { "formId": "…", "formDataId": "记录 id", "fieldId": "可选，只看某字段" }
   ```

3. `data` 按 `"<时间>--<操作人ID>"` 分组，逐组读 `[{id, oldValue, newValue}]`；`id` 是字段 ID，用 `formItems[].id → title` 翻译成中文字段名，按时间倒序讲清「谁在什么时候把哪个字段从什么改成什么」。

#### 示例 5：查某表单的 Excel 导入情况

1. `work_models_imports_list`：

   ```json
   { "formId": "…", "current": 1, "size": 20, "status": 2 }
   ```

2. 取 `records[].importRecordId`，再查结果：

   ```json
   { "formId": "…", "importRecordId": "…" }
   ```

3. 输出状态、校验通过/失败行数；`status = 2` 时说明「通过 N 行只代表校验通过，不代表已写入」，并把 `errorMsg` 原样给出。

#### 示例 6：新增一条记录（写操作，须先确认）

1. `work_models_form_info` 取 `formItems[]`，确认必填字段与各自 `id`。
2. **向用户确认**「模型 + 各字段值」。
3. `work_models_records_save`：

   ```json
   { "formId": "…", "formData": { "field…": "值" } }
   ```

4. 用返回的记录 ID 调 `work_models_records_data` 回读，核对字段值后再说「已新增」。

#### 示例 7：删除一条记录（写操作，须先确认）

1. `work_models_records_search` 找到目标记录 → 取 `id`。
2. **向用户确认**「模型 + 记录 ID + 记录标识字段」。
3. `work_models_records_delete`：

   ```json
   { "formId": "…", "id": "…" }
   ```

4. 重新 `work_models_records_search` 回读，确认记录已消失（必要时 `work_models_recycle_bin_search` 确认已进回收站）。

#### 示例 8：Excel 批量导入（写操作，须先确认）

1. `work_models_list` / `work_models_form_info` 确认模型与字段：

   ```json
   { "formId": "…" }
   ```

2. `work_models_imports_download_template` 取模板，核对列名与 `formItems[].title` 一致：

   ```json
   { "formId": "…" }
   ```

   → `data.downloadUrl` 下载模板（保留 1 天）。

3. **向用户确认**「模型 + 文件名 + 行数 + 字段范围」（流程模型另确认发起部门 `deptId`）。

4. `work_models_imports`（`file.contentBase64` 为标准 Base64，≤ 5MB）：

   ```json
   { "formId": "…", "file": { "fileName": "导入.xlsx", "contentType": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "contentBase64": "…" } }
   ```

   → `data` 是导入记录 ID。

5. `work_models_imports_result` 轮询到终态：

   ```json
   { "formId": "…", "importRecordId": "…" }
   ```

   `status = 2` 时再调 `work_models_imports_errors` 取失败行明细，把 `errorMsg` 与错误文件地址原样给出。

6. 用 `work_models_records_search` 确认目标记录数变化，再向用户报「成功 N 行 / 失败 M 行」。

#### 示例 9：上传附件并挂到记录（写操作，须先确认）

1. **向用户确认**文件、目标模型、目标记录与字段。
2. `work_files_upload`：

   ```json
   { "isImg": false, "file": { "fileName": "合同.pdf", "contentType": "application/pdf", "contentBase64": "…" } }
   ```

   → `data` 为 `{id, name, size, isImage, url}`。
3. `work_models_records_save` 按该附件组件的 `valueType` 格式把返回值写进 `formData`。
4. `work_models_records_data` 回读，确认字段已挂上且可访问。

## 输出要求

- **不发明数据。** 取不到就说明卡在哪一步（缺 ID、无权限视图、接口未授权、无对应工具）。
- 字段名用中文 `title`；记录 ID、模型 ID 等标识可以原样给出，便于用户复核。
- 列表型结论写清返回形态与数量口径：分页工具用 `total`，`work_models_list` / `work_departments_search` / `work_apps_list` / `work_users_departments_list` 用数组长度。
- 涉及人员手机号、证件号、法人纳税号、导入/归档 `fileUrl`、模板与错误明细 `downloadUrl`、上传返回的 `url` 时按最小必要输出，不整段搬运。
- 写操作必须单独交代：改了什么（模型 / 字段 / 记录 ID / 条数）、回读结果是否与预期一致；未回读不得写成「已成功」。
- 导入类结论分开写「提交成功」与「导入完成」：前者只说拿到了导入记录 ID，后者必须给 `status`、成功/失败行数和错误明细出处。
- 未实测的能力（10 支写工具、`work_users_search`、`work_models_components_related_records`）首次使用前先声明「未验证」，并按最小样本执行。
