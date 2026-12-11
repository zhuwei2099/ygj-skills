# 随访与质保卡接口

> 基线：2026-12-11 `tools/list`。本文只记录 schema 级契约；除文中明确标注的最小只读样本外，随访详情、表单回显和所有写接口的运行时行为仍需首次使用时复核。

## 一、工具分组

### 只读（7）

| 工具 | 必要参数 | 用途 / 形态 |
| --- | --- | --- |
| `clinics_followup_content_list` | `clinic_id` | 门店 + 连锁已启用随访内容模板；`data` 裸数组 |
| `clinics_followup_result_list` | `clinic_id` | 门店 + 连锁已启用随访结果模板；`data` 裸数组 |
| `clinics_list_warranty_cards` | `clinicId`、`startDate`、`endDate` | 门店发卡清单；分页对象 |
| `patients_list_warranty_cards` | `patientId` | 患者质保卡；裸数组、不分页 |
| `patients_followup_detail` | `id` | 随访详情：就诊、医生、节点、历史执行记录 |
| `patients_followup_get_execute_data` | `id` | 执行随访表单回显 |
| `patients_followup_get_followup_data` | `id` | 历史随访结果编辑表单回显 |

### 写（7，默认不执行）

| 工具 | 必要参数 | 作用与风险 |
| --- | --- | --- |
| `patients_followup_create_plan` | `appointId`、`category`、`createEmployeeId`、`creationMode`、`timeMode`、`planList` | 新建随访计划；节点可一次建完，也可完成上一节点后再生成 |
| `patients_followup_cancel` | `id` | 标记已取消；保留记录供查看 |
| `patients_followup_delete` | `id` | 删除随访记录；按不可恢复高风险操作处理 |
| `patients_followup_execute_plan` | `id`、`clinicId`、`followupDate`、`status` | 保存一次随访执行结果，可能生成下一计划节点 |
| `patients_followup_schedule_again` | `followupId`、`planDate` | 沿用原患者、预约、医生等信息再次安排随访 |
| `patients_followup_update_pending` | `id`、`clinicId` | 修改待计划随访的日期、人员、项目和内容 |
| `patients_followup_update_result` | `id`、`clinicId` | 对已登记结果做局部修订，至少提交一个修改项 |

## 二、状态与枚举

| 字段 | 取值 |
| --- | --- |
| 随访状态 `status` | `0-待计划`、`1-随访完成`、`2-未成功`、`3-已取消` |
| 创建模式 `creationMode` | `1-一次性创建随访计划`、`2-待上一计划完成后生成下一计划` |
| 时间模式 `timeMode` | `1-绝对时间模式`、`2-相对时间模式` |
| 计划延迟单位 `delayUnit` | `1-天`、`2-周`、`3-月` |
| 是否继续跟进 `continueTrace` | `0-否`、`1-是` |
| 质保卡状态 `statusStr` | `0-未领取`、`1-已领取`、`2-已作废`；多个值用英文逗号分隔 |

> `patients_followup_execute_plan` 的工具级说明把 `status=3` 也列为可传值，但字段级说明只列 `1-随访完成`、`2-未成功`。两者尚未通过运行时统一，首次使用必须先确认。

## 三、参数命名陷阱

- 两个门店随访基础数据工具使用 **snake_case `clinic_id`**，不是 `clinicId`。
- `clinics_list_warranty_cards` 使用 `clinicId`、`startDate`、`endDate`。
- 随访写工具中，`patients_followup_execute_plan`、`patients_followup_update_pending`、`patients_followup_update_result` 需要 `clinicId`；其余随访写工具不传 `clinicId`，归属由服务端按租户校验。
- `patients_followup_create_plan` 的 `patientId` 可省略，由 `appointId` 补齐；`createEmployeeId` 必须先取得，不能猜测。
- `planList` 的每个节点必填 `delayNum`、`delayUnit`、`followupEmployeeId`、`followupContent`。
- 工具说明要求 `planList` **至少一个节点**；当前 inputSchema 未见 `minItems`，首次使用需按运行时要求复核空数组行为。

## 四、标准流程

### 1. 查询基础数据

1. 从 `employees_list_work_clinic` 取得目标 `clinicId` 并过白名单。
2. 调 `clinics_followup_content_list` 时传 `clinic_id`，取 `id` 与 `content`。
3. 调 `clinics_followup_result_list` 时传 `clinic_id`，取结果模板 `id` 与 `content`。
4. 模板的 `is_chain=0` 表示门店模板，`1` 表示连锁模板。

### 2. 新建随访计划（写）

1. 先定位预约或患者，确认目标门店在白名单内。
2. 取得 `createEmployeeId`、随访类型 `category` 和随访人员 ID。
3. 根据用户要求选择 `creationMode` 与 `timeMode`，逐节点组装 `planList`。
4. 向用户确认患者 / 预约、节点计划日期或延迟、随访人员和内容后再调用。
5. 写后通过 `patients_list_followups` 或 `patients_followup_detail` 回读，核对节点和状态。

### 3. 执行随访（写）

1. 调 `patients_followup_get_execute_data(id)` 获取回显。
2. 确认实际 `followupDate`、`clinicId`、结果状态及本次沟通内容。
3. 提交 `patients_followup_execute_plan`。
4. 若返回下一节点 `data.id` / `planDate`，明确告知用户已生成或提示下一节点。
5. 回读 `patients_followup_detail` 或 `patients_list_followups` 验证状态。

### 4. 修订历史结果（写）

1. 调 `patients_followup_get_followup_data(id)`。
2. 只提交真正变化的字段；至少一个修改项。
3. 提交前说明原值、新值和记录状态。
4. 调用 `patients_followup_update_result`。
5. 再次读取结果表单或详情确认。

### 5. 改期 / 再次安排 / 取消 / 删除（写）

- 待计划记录改期：`patients_followup_update_pending`。
- 已完成 / 未成功记录需要新增下一次安排：`patients_followup_schedule_again`。
- 不再需要该次随访但保留历史：`patients_followup_cancel`。
- 误建或重复且用户明确要求清理：`patients_followup_delete`；先确认记录对象和删除范围。
- 所有路径都必须单对象执行并在写后回读。

## 五、质保卡查询

### 门店清单

`clinics_list_warranty_cards`：

- 必填 `clinicId`、`startDate`、`endDate`，按发卡时间筛选，结束日包含全天。
- `statusStr` 可传 `0`、`1`、`2` 或英文逗号组合。
- `current` 默认 1；`size` 默认 20、最大 100。
- 返回分页对象，`total` 按质保卡张数计算。

### 患者清单

`patients_list_warranty_cards`：

- 必填 `patientId`，可选 `statusStr`。
- 返回裸数组、不分页。
- 可见门店范围服从当前账号业务权限。
- `canExtend` 仅在患者接口计算，表示会员延保资格。

### 质保卡字段

- 主卡字段包括卡号、发卡门店、发卡时间、领取时间、状态、患者快照和备注。
- `details[]` 包含收费项目、组合、次数、牙位、质保起止、原质保月数、额外延保月数等。
- `warrantyMonths` / `extendWarrantyMonths` 中 `0` 表示无质保 / 无延保，`-1` 表示终身。
- `patientPhone` 只按脱敏值使用，不主动外发完整联系方式。
- 响应可能回显 `tenantId`，只用于展示或自查，禁止回填请求头或下次调用参数。

## 六、最小样本记录（2026-12-11）

- `clinics_followup_content_list`：`code=200`，`data` 裸数组。
- `clinics_followup_result_list`：`code=200`，`data` 裸数组。
- `clinics_list_warranty_cards`：`code=200`，`data.records/total/current/size/pages` 分页对象。
- `patients_list_warranty_cards`：`code=200`，`data` 裸数组。

其余新增工具仅完成 schema 读取与空参授权探测。14/14 均返回缺少必填字段，说明当前账号已授权，但不代表运行时结果结构已全部验证。
