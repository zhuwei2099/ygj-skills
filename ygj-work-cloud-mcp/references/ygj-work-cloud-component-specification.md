# 工作云表单组件数据格式规范

> 阅读方式：开头是全局约定（接口、保存 / 删除 / 查询报文、差异总表）；之后**每个组件一个一级章节**，统一按「提交报文（新增 / 修改）」和「查询结果报文」展开；末尾是服务端规则、安全检查与版本记录。
>
> 标注**实测**的查询形态来自 2026-11-30 对「验证专用」应用 17 个普通表单的只读验证；未标注的属于契约描述或**未验证**。

---

## 通用：接口定位

| 项 | 内容 |
| --- | --- |
| MCP 工具名 | `work_models_records_save`（`tools/list` 实测） |
| 设计文档接口代码 | `work_records_save`（同一能力，以 `tools/list` 名称为准） |
| MCP 直连 URL | `POST /mcp/v1/models/{formId}/records/save` |
| MCP 网关 URL | `POST /lf-work-openapi/mcp/v1/models/{formId}/records/save` |
| 原生业务接口 | `POST /lf-work/form/model/{formId}/saveData`；`FromDataDto` → `R<String>` |
| 接口版本 | v1.0（产品 26.10.1） |
| 数据格式 | JSON（UTF-8） |
| 适用范围 | **仅普通表单（`type=form`）**；流程模型写入必须走 `work_models_process_start` |

服务端保存路径调用 `McpMutationGuard.model`，强制 `ModelTypeEnum.FROM`，流程模型无法经此接口写入。

### 请求头

| 参数 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| `Blade-TenantId` | String | 是 | 当前租户 |
| `Blade-AccountId` | String | 是 | 当前登录身份 |
| `Content-Type` | String | 是 | `application/json` |

- 平台 → MCP 入口走可信身份桥接；直调原生接口沿用前端认证链路（`Authorization` 客户端认证 + `Blade-Auth` 登录令牌），以部署配置为准。
- **凭据不进 Body、不作为 Tool 业务参数。**
- **该表描述原生 / 直调入口。** 经 MCP 工具调用时，调用方不得把 `Blade-TenantId` / `Blade-AccountId` 当业务参数或请求头手工传入；桥接层从 OAuth Token 与服务端授权上下文注入身份。

### 路径参数

| 参数 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| `formId` | String | 是 | 目标普通表单模型 ID，来自 `work_models_list` 的 `records[].formId` |

### 请求体

| 参数 | 字段含义 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| `formDataId` | 表单主记录 ID | String | 否 | 传已有主记录 ID = **修改**；省略 / `null` / 空字符串 = **新增**；纯空白拒绝 |
| `formData` | 表单数据 | Object | 是 | 键为组件字段 ID，值为组件原始值；支持完整对象或局部修改 |
| `formData.{fieldId}` | 组件原始值 | 按组件类型 | 按字段配置 | `{fieldId}` 取 `formItems[].id`，**不是** `name`，也不是中文字段名 |

---

## 通用：保存报文（新增 / 修改）

```json
{
  "formDataId": "<修改时传，新增时省略>",
  "formData": {
    "<fieldId>": "<按组件格式的值>"
  }
}
```

- Java 侧请求类型是 `Map<String, Object>`，**不要求**客户端增加 `valueType` 等包装；嵌套数组、对象及关联 JSON 字符串保持原生形状。
- **局部修改**只处理本次 Map 中出现的字段；计算公式、条件计算按模型配置重算。
- 明确清空必须使用组件实际空值（`null` / `""` / `[]`）；**不能**把未读取、脱敏或无权值当成空值写回。
- 提交明细数组（`TableList`）时要携带**要保留的整组行**，服务端按整组覆盖。
- `formDataId` 是**记录 ID**，不是某个字段数据表的主键。

### 完整保存请求示例

以下 31 个字段为 W15 的 Swagger 保存请求示例，覆盖除 `MoneyInput`、`SpanLayout` 之外的组件。**示例值须替换为真实值，并满足模型配置与当前支持范围。**

```http
POST /mcp/v1/models/form_demo/records/save HTTP/1.1
Blade-TenantId: 000000
Blade-AccountId: 10086
Content-Type: application/json
```

```json
{
  "formDataId": "64f1c2e0aabbccdd00112233",
  "formData": {
    "field_TextInput": "张三",
    "field_TextareaInput": "这是一段多行备注内容",
    "field_NumberInput": 12.5,
    "field_AmountInput": 1999.5,
    "field_SelectInput": "选项1",
    "field_MultipleSelect": ["选项1", "选项2"],
    "field_SelectPlus": ["v1", "v2"],
    "field_TimePicker": "09:30",
    "field_TimeRangePicker": ["09:00", "18:00"],
    "field_DateTime": "2025-11-23 14:30",
    "field_DateTimeRange": ["2025-11-01", "2025-11-30"],
    "field_ImageUpload": [
      {
        "name": "a.png",
        "url": "/blade-resource/oss/endpoint/work/xxx/a.png",
        "size": 1024
      }
    ],
    "field_FileUpload": [
      {
        "name": "合同.pdf",
        "url": "/blade-resource/oss/endpoint/work/xxx/合同.pdf",
        "size": 2048
      }
    ],
    "field_UserPicker": [
      {
        "id": "u10001",
        "name": "李四",
        "type": "user",
        "avatar": "https://example.com/avatar/u10001.png"
      }
    ],
    "field_DeptPicker": [
      {
        "id": "d20001",
        "name": "研发部",
        "type": "dept"
      }
    ],
    "field_LegalPicker": [
      {
        "id": "l30001",
        "name": "某某科技有限公司"
      }
    ],
    "field_IdNumber": [
      {
        "type": "idcard",
        "number": "110101199001011234"
      }
    ],
    "field_PhoneNumber": [
      {
        "areaCode": "+86",
        "number": "13800138000"
      }
    ],
    "field_Score": 4.5,
    "field_Provinces": "广东省-深圳市-南山区",
    "field_SignPanel": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAAB...",
    "field_Location": "深圳市南山区科技园南路某某大厦",
    "field_SerialNumber": "SN20251123001",
    "field_CalcFormula": 123.45,
    "field_RelatedCalcFormula": 88.8,
    "field_ConditionCalculation": {
      "value": 100,
      "adjustment": false
    },
    "field_TableList": [
      {
        "col_TextInput": "明细行1",
        "col_NumberInput": 10,
        "col_UserPicker": [
          {
            "id": "u10002",
            "name": "王五",
            "type": "user"
          }
        ]
      },
      {
        "col_TextInput": "明细行2",
        "col_NumberInput": 20,
        "col_UserPicker": []
      }
    ],
    "field_RelatedTable": "{\"relatedFormId\":\"f2\",\"relatedFormRecordId\":\"r9\",\"displayFields\":[{\"relatedTableId\":\"df1\",\"fieldName\":\"客户名称\",\"fieldValue\":\"示例客户\"}]}",
    "field_RelatedTableIntable": "{\"relatedFormId\":\"f3\",\"relatedFormRecordId\":\"r10\",\"displayFields\":[{\"relatedTableId\":\"df2\",\"fieldName\":\"合同编号\",\"fieldValue\":\"HT-2025-001\"}]}",
    "field_ProcessIndex": [
      {
        "id": "inst1",
        "name": "请假申请",
        "startUser": {
          "id": "u10001",
          "name": "李四"
        },
        "createTime": "2025-11-23 10:00:00"
      }
    ],
    "field_OuterForm": {
      "innerFieldA": 1,
      "innerFieldB": "外部表单字段值"
    }
  }
}
```

> 前端原生提交无统一序列化，值为各组件 `v-model` 当前值；`SelectPlus` 固定选项时取 `option.value`；`RelatedTable` 清空时为 `null`。MCP 侧按本文件格式组装，不依赖前端序列化实现。

---

## 通用：删除报文（记录级）

**删除不按组件执行**：工作云没有「删除某个组件值」的接口，只有整条主记录的删除 / 回收站恢复。组件章节只描述提交值，删除统一按本节执行。

| 操作 | 工具 | 入参 | 返回 |
| --- | --- | --- | --- |
| 单条删除 | `work_models_records_delete` | `formId`、`id` | 布尔 |
| 批量删除 | `work_models_records_batch_delete` | `formId`、`ids[]` | 布尔 |
| 回收站恢复 | `work_models_records_restore` | `formId`、`formRecordIds[]` | 布尔 |

```json
{ "formId": "<formId>", "id": "<记录ID>" }
```

- 仅**普通表单主记录**；流程模型记录的删除 / 恢复未实测。
- 删除后走 `work_models_recycle_bin_search` 或 `work_models_records_search` 回读。
- 批量删除**禁止遍历列表自动执行**。

---

## 通用：查询报文

### `records_search` 包络

```json
{
  "formId": "<formId>",
  "authGroupId": "<视图ID>",
  "current": 1,
  "size": 20
}
```

`data = { records[], total, size, current, pages }`；每条记录含 `formDatas[]`，每项：

```json
{
  "id": "<字段ID>",
  "name": "<组件类型>",
  "title": "<中文字段名>",
  "valueType": "String | Number | Date | User | Dept | Array | Object",
  "fieldValue": "<展示值>",
  "format": "<日期格式，部分组件有>",
  "max": "<部分组件有>",
  "relatedFormName": "<关联表单类组件有>"
}
```

### `records_data` 包络

```json
{
  "formId": "<formId>",
  "authGroupId": "<视图ID>",
  "formRecordId": "<记录ID>",
  "schemaVersionMode": "CURRENT"
}
```

`data` 为模型元信息 + `formItems[]` + `formDataId` + `formData` + `staterUser`；其中：

```json
{ "formData": { "<字段ID>": "<值>" } }
```

### 查询共同约定

- **只返回有值的字段**：空字段直接不出现，不会给 `null` 占位。「查询里没有该字段」**不能**推断为「该字段已被清空」。
- **标量值一律是字符串**：`Number` 组件返回 `"0.00"`，`Date` 组件返回 `"2026-06-09 00:00"`。`valueType` 只表示语义类型，**不代表 JSON 运行时类型**。
- 只有多值 / 结构化组件返回数组或对象。
- `work_models_records_changes_search` 的 `oldValue` / `newValue` 同样是**字符串化存储值**。

---

## 通用：保存与查询的差异

| 现象 | 涉及组件 | 处理 |
| --- | --- | --- |
| 数值被字符串化 | `NumberInput`、`AmountInput`、`Score`、`CalcFormula`、`RelatedCalcFormula`、`MoneyInput` | 保存前 `Number(v)`；空值仍用 `null` |
| `records_search` 的 `TableList` 是嵌套元数据数组 | `TableList` | 不要直接回写，取 `records_data` 的行对象数组 |
| `records_search` 的 `RelatedTable` 是对象 | `RelatedTable`、`RelatedTableIntable` | 取 `records_data` 的 JSON 字符串，或去掉 `sourceData` 后 `JSON.stringify` |
| 手机号 / 证件号脱敏 | `PhoneNumber`、`IdNumber` | 查询值不可回写；需要修改时由用户提供完整值 |
| 空字段不出现 | 全部 | 清空必须显式构造 `null` / `""` / `[]` |
| UI 状态字段混入候选 | `UserPicker`、`DeptPicker`、`LegalPicker` | 只保留必要字段；`selected` / `checked` 是否被保存接受**未验证** |

---

## 通用：值形态索引

| 形态 | 组件 |
| --- | --- |
| 字符串 | `TextInput`、`TextareaInput`、`SelectInput`、`TimePicker`、`DateTime`、`SignPanel`、`Location`、`Provinces`、`SerialNumber` |
| 数字 / `null` | `NumberInput`、`AmountInput`、`MoneyInput`、`Score`、`CalcFormula`、`RelatedCalcFormula` |
| 字符串数组 | `MultipleSelect`、`SelectPlus`、`TimeRangePicker`、`DateTimeRange` |
| 对象数组 | `UserPicker`、`DeptPicker`、`LegalPicker`、`IdNumber`、`PhoneNumber`、`FileUpload`、`ImageUpload`、`ProcessIndex`、`TableList` |
| 普通对象 | `ConditionCalculation`、`OuterForm` |
| JSON 字符串 | `RelatedTable`、`RelatedTableIntable` |
| 不承载值 | `SpanLayout`、`TitleComponent` |

---

## 组件：TextInput

### 提交报文（TextInput）

- **新增**：`{ "formData": { "field_text": "办公用品" } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_text": "办公用品" } }`（局部修改可只带该字段）

### 查询结果报文（TextInput）

- `records_search.formDatas[]`（实测）：

  ```json
  { "id": "field_text", "name": "TextInput", "title": "单行文本", "valueType": "String", "fieldValue": "办公用品" }
  ```

- `records_data.formData`（实测）：`{ "field_text": "办公用品" }`
- 回写：直接使用；按字段长度和输入规则校验。

---

## 组件：TextareaInput

### 提交报文（TextareaInput）

- **新增**：`{ "formData": { "field_textarea": "第一行说明\n第二行说明" } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_textarea": "第一行说明\n第二行说明" } }`

### 查询结果报文（TextareaInput）

- `records_search.formDatas[]`（实测）：`{ "name": "TextareaInput", "valueType": "String", "fieldValue": "第一行说明\n第二行说明" }`
- `records_data.formData`（实测）：`{ "field_textarea": "第一行说明\n第二行说明" }`
- 回写：直接使用；保留换行。

---

## 组件：SelectInput

### 提交报文（SelectInput）

- **新增**：`{ "formData": { "field_select": "办公用品" } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_select": "办公用品" } }`

### 查询结果报文（SelectInput）

- `records_search.formDatas[]`（实测）：`{ "name": "SelectInput", "valueType": "String", "fieldValue": "选项1" }`
- `records_data.formData`（实测）：`{ "field_select": "选项1" }`
- 回写：直接使用；值必须是当前组件允许的**原始选项文案**。

---

## 组件：MultipleSelect

### 提交报文（MultipleSelect）

- **新增**：`{ "formData": { "field_multi": ["办公用品", "设备"] } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_multi": ["办公用品", "设备"] } }`

### 查询结果报文（MultipleSelect）

- `records_search.formDatas[]`（实测）：`{ "name": "MultipleSelect", "valueType": "Array", "fieldValue": ["选项1", "选项2"] }`
- `records_data.formData`（实测）：`{ "field_multi": ["选项2"] }`
- 回写：直接使用；**不要**拼成逗号字符串；清空用 `[]`。

---

## 组件：SelectPlus

### 提交报文（SelectPlus）

- **新增**：`{ "formData": { "field_select_plus": ["OPTION_A"] } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_select_plus": ["OPTION_A"] } }`

### 查询结果报文（SelectPlus）

- **未验证**（样本未覆盖）：预期 `valueType = "Array"`、`fieldValue` 为原始 `value` 数组。
- 回写：保留数组形态；**单选也是数组**；候选按实际配置校验，不自行执行外部数据源脚本。

---

## 组件：NumberInput

### 提交报文（NumberInput）

- **新增**：`{ "formData": { "field_number": 12.5 } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_number": 12.5 } }`

### 查询结果报文（NumberInput）

- `records_search.formDatas[]`（实测）：`{ "name": "NumberInput", "valueType": "Number", "fieldValue": "0.00" }` — **是字符串**
- `records_data.formData`（实测）：`{ "field_number": "0.00" }`
- 回写：先 `Number("0.00")` 再提交；空值用 `null`，**不能当 0**。

---

## 组件：AmountInput

### 提交报文（AmountInput）

- **新增**：`{ "formData": { "field_amount": 128.5 } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_amount": 128.5 } }`

### 查询结果报文（AmountInput）

- `records_search.formDatas[]`（实测）：`{ "name": "AmountInput", "valueType": "Number", "fieldValue": "3.00" }`
- `records_data.formData`（实测）：`{ "field_amount": "3.00" }`
- 回写：转 Number；不能带货币符号或千分位分隔符。

---

## 组件：MoneyInput

### 提交报文（MoneyInput）

- **新增**：`{ "formData": { "field_money": 256.75 } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_money": 256.75 } }`

### 查询结果报文（MoneyInput）

- **未验证**（样本未覆盖）：预期与 `AmountInput` 一致，`fieldValue` 为数字字符串。
- 回写：转 Number；遵守组件实际配置。

---

## 组件：Score

### 提交报文（Score）

- **新增**：`{ "formData": { "field_score": 4.5 } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_score": 4.5 } }`

### 查询结果报文（Score）

- `records_search.formDatas[]`（实测）：`{ "name": "Score", "valueType": "Number", "fieldValue": "4" }`
- `records_data.formData`（实测）：`{ "field_score": "4" }`
- 回写：转 Number；遵守最大分值、是否允许半分等配置。

---

## 组件：TimePicker

### 提交报文（TimePicker）

- **新增**：`{ "formData": { "field_time": "09:30" } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_time": "09:30" } }`

### 查询结果报文（TimePicker）

- `records_search.formDatas[]`（实测）：`{ "name": "TimePicker", "valueType": "Date", "fieldValue": "07:41:53" }`
- `records_data.formData`（实测）：`{ "field_time": "07:41:53" }`
- ⚠️ 实测该组件 `props.format` 可能缺失，查询返回 `HH:mm:ss`；文档示例 `HH:mm` 不是唯一形态。
- 回写：按组件实际格式；拿不准时以查询返回的字符串为准。

---

## 组件：DateTime

### 提交报文（DateTime）

- **新增**：`{ "formData": { "field_datetime": "2026-11-05 09:30:00" } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_datetime": "2026-11-05 09:30:00" } }`

### 查询结果报文（DateTime）

- `records_search.formDatas[]`（实测）：`{ "name": "DateTime", "valueType": "Date", "format": "YYYY-MM-DD HH:mm", "fieldValue": "2026-06-09 00:00" }`
- `records_data.formData`（实测）：`{ "field_datetime": "2026-06-09 00:00" }`
- ⚠️ `records_data` 不返回 `format`，需从 `formItems[].props.format` 取。
- 回写：按 `props.format`，**不统一改成 ISO 时间**。

---

## 组件：TimeRangePicker

### 提交报文（TimeRangePicker）

- **新增**：`{ "formData": { "field_time_range": ["09:00", "18:00"] } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_time_range": ["09:00", "18:00"] } }`

### 查询结果报文（TimeRangePicker）

- **未验证**（样本未覆盖）：预期 `valueType = "Array"`、`fieldValue` 为起止两个字符串。
- 回写：保留两元素数组，各自遵守 `props.format`。

---

## 组件：DateTimeRange

### 提交报文（DateTimeRange）

- **新增**：`{ "formData": { "field_datetime_range": ["2026-11-01", "2026-11-30"] } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_datetime_range": ["2026-11-01", "2026-11-30"] } }`

### 查询结果报文（DateTimeRange）

- **未验证**（样本未覆盖）：预期 `valueType = "Array"`、`fieldValue` 为起止两个字符串。
- 回写：保留两元素数组，各自遵守 `props.format`。

---

## 组件：UserPicker

### 提交报文（UserPicker）

- **新增**：

  ```json
  { "formData": { "field_user": [{ "id": "user_demo", "name": "示例用户", "type": "user" }] } }
  ```

- **修改**：同上，外层加 `"formDataId": "<记录ID>"`。

### 查询结果报文（UserPicker）

- `records_search.formDatas[]`（实测）：

  ```json
  {
    "name": "UserPicker",
    "valueType": "User",
    "fieldValue": [{ "id": "…", "name": "…", "type": "user", "phone": "131****1206", "phoneNumber": "13100201206", "idNumber": "4306…", "jobNumber": "…", "mainDeptId": "…", "mainDeptName": "…", "selected": true, "status": "0" }]
  }
  ```

- `records_data.formData`（实测）：同结构数组。
- ⚠️ 元素可能带**原始** `phoneNumber` / `idNumber`（隐私）以及 `selected` / `status` 等 UI 字段；**不要整包外发**。
- 回写：即使单选也传数组；保留真实候选的 `id` / `name` / `type`；是否接受 `selected` / `status` **未验证**，只保留必要字段最稳。

---

## 组件：DeptPicker

### 提交报文（DeptPicker）

- **新增**：`{ "formData": { "field_dept": [{ "id": "dept_demo", "name": "示例部门", "type": "dept" }] } }`
- **修改**：同上，外层加 `"formDataId": "<记录ID>"`。

### 查询结果报文（DeptPicker）

- `records_search.formDatas[]`（实测）：

  ```json
  { "name": "DeptPicker", "valueType": "Dept", "fieldValue": [{ "id": "…", "name": "研发部", "type": "dept", "selected": false }] }
  ```

- `records_data.formData`（实测）：同结构数组。
- 回写：即使单选也传数组；保留真实候选字段。

---

## 组件：LegalPicker

### 提交报文（LegalPicker）

- **新增**：

  ```json
  { "formData": { "field_legal": [{ "id": "legal_demo", "name": "示例企业", "uscc": "示例统一社会信用代码" }] } }
  ```

- **修改**：同上，外层加 `"formDataId": "<记录ID>"`。

### 查询结果报文（LegalPicker）

- `records_search.formDatas[]`（实测）：

  ```json
  { "name": "LegalPicker", "valueType": "LegalPicker", "fieldValue": [{ "id": "…", "name": "…", "uscc": "…", "checked": true }] }
  ```

- `records_data.formData`（实测）：同结构数组。
- ⚠️ 该组件 `valueType` 实测为 `LegalPicker`，与常规枚举不同；部分实例可能缺失 `valueType`。
- 回写：保留 `id` / `name` / `uscc`；`checked` 是否被接受**未验证**。

---

## 组件：IdNumber

### 提交报文（IdNumber）

- **新增**：`{ "formData": { "field_id_number": [{ "type": "other", "number": "DEMO-ID-001" }] } }`
- **修改**：同上，外层加 `"formDataId": "<记录ID>"`。

### 查询结果报文（IdNumber）

- `records_search.formDatas[]`（实测）：

  ```json
  { "name": "IdNumber", "valueType": "Array", "fieldValue": [{ "type": "idcard", "number": "4306**********5543" }] }
  ```

- `records_data.formData`（实测）：同结构，`number` 为**脱敏值**。
- ⚠️ **查询值不能整包回写**，否则脱敏值会被固化；修改证件号必须由用户提供完整值。
- 回写：`type` 遵守组件配置及证件类型枚举。

---

## 组件：PhoneNumber

### 提交报文（PhoneNumber）

- **新增**：`{ "formData": { "field_phone": [{ "areaCode": "+86", "number": "13800000000" }] } }`
- **修改**：同上，外层加 `"formDataId": "<记录ID>"`。

### 查询结果报文（PhoneNumber）

- `records_search.formDatas[]`（实测）：

  ```json
  { "name": "PhoneNumber", "valueType": "Array", "fieldValue": [{ "areaCode": "+86", "number": "131****1206" }] }
  ```

- `records_data.formData`（实测）：同结构，`number` 为**脱敏值**。
- ⚠️ **查询值不能整包回写**；需要改号时由用户提供完整号码。
- 回写：`number` 必须是字符串。

---

## 组件：FileUpload

### 提交报文（FileUpload）

- **新增**：

  ```json
  { "formData": { "field_file": [{ "id": "work/demo.pdf", "size": 1024, "isImage": false, "name": "demo.pdf", "url": "https://files.example.invalid/work/demo.pdf" }] } }
  ```

- **修改**：同上，外层加 `"formDataId": "<记录ID>"`；替换附件时提交**替换后的整组对象**；清空该字段传 `[]`。

### 查询结果报文（FileUpload）

- `records_search.formDatas[]`（实测）：

  ```json
  { "name": "FileUpload", "valueType": "Array", "fieldValue": [{ "id": "000000/upload/.../x.xlsx", "isImage": false, "name": "x.xlsx", "size": 9210, "url": "https://..." }] }
  ```

- `records_data.formData`（实测）：同结构数组。
- 回写：直接使用；对象必须来自 `work_files_upload` 的返回，不得伪造 `url` / `id`。

---

## 组件：ImageUpload

### 提交报文（ImageUpload）

- **新增**：

  ```json
  { "formData": { "field_image": [{ "id": "work/demo.png", "size": 2048, "isImage": true, "name": "demo.png", "url": "https://files.example.invalid/work/demo.png" }] } }
  ```

- **修改**：同上，外层加 `"formDataId": "<记录ID>"`；清空该字段传 `[]`。

### 查询结果报文（ImageUpload）

- `records_search.formDatas[]`（实测）：

  ```json
  { "name": "ImageUpload", "valueType": "Array", "fieldValue": [{ "id": "000000/upload/.../x.png", "isImage": true, "name": "x.png", "size": 1527265, "url": "https://..." }] }
  ```

- `records_data.formData`（实测）：同结构数组。
- 回写：直接使用；`isImage` **不替代**服务端文件内容校验。

---

## 组件：SignPanel

### 提交报文（SignPanel）

- **新增**：**不可写**，省略该字段。
- **修改**：**不可写**，省略该字段，或保留原值。

原生值格式仅为说明：`"data:image/png;base64,<真实签名图片的Base64编码>"`。开放接口（MCP）不接受新增、替换或清空已有签名。

### 查询结果报文（SignPanel）

- `records_search.formDatas[]`（实测）：`{ "name": "SignPanel", "valueType": "String", "fieldValue": "data:image/png;base64,..." }`
- `records_data.formData`（实测）：同形态字符串。
- 回写：**一律省略**，不要携带查询值。

---

## 组件：Location

### 提交报文（Location）

- **新增**：`{ "formData": { "field_location": "上海市黄浦区示例路1号" } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_location": "上海市黄浦区示例路1号" } }`

### 查询结果报文（Location）

- `records_search.formDatas[]`（实测）：`{ "name": "Location", "valueType": "Object", "fieldValue": "内蒙古自治区-通辽市-开鲁县…" }` — **`valueType` 是 `Object`，实际返回字符串**
- `records_data.formData`（实测）：字符串。
- 回写：直接使用；**不传经纬度对象**。

---

## 组件：Provinces

### 提交报文（Provinces）

- **新增**：`{ "formData": { "field_provinces": "湖南省-长沙市-岳麓区" } }`
- **修改**：`{ "formDataId": "<记录ID>", "formData": { "field_provinces": "湖南省-长沙市-岳麓区" } }`

### 查询结果报文（Provinces）

- `records_search.formDatas[]`（实测）：`{ "name": "Provinces", "valueType": "String", "fieldValue": "河北省-秦皇岛市-山海关区" }`
- `records_data.formData`（实测）：字符串。
- 回写：直接使用；按 `-` 连接的名称，层级数按组件配置。

---

## 组件：RelatedTable

### 提交报文（RelatedTable）

- **新增**：

  ```json
  { "formData": { "field_related": "{\"relatedFormId\":\"form_related_demo\",\"relatedFormRecordId\":\"record_related_demo\"}" } }
  ```

- **修改**：同上，外层加 `"formDataId": "<记录ID>"`；清空该字段传 `null`。

### 查询结果报文（RelatedTable）

- `records_search.formDatas[]`（实测）：**对象**

  ```json
  { "name": "RelatedTable", "valueType": "Object", "fieldValue": { "relatedFormId": "…", "relatedFormRecordId": "…", "sourceData": "null", "displayFields": [] } }
  ```

- `records_data.formData`（实测）：**JSON 字符串**

  ```json
  { "field_related": "{\"relatedFormId\":\"…\",\"relatedFormRecordId\":\"…\",\"displayFields\":[]}" }
  ```

- 回写：用 `records_data` 的字符串；若只有 search 值，去掉 `sourceData` 后 `JSON.stringify`。显示字段由服务端重建，不必自行拼 `displayFields`。

---

## 组件：RelatedTableIntable

### 提交报文（RelatedTableIntable）

- **新增**：在所属明细行的对应列中传 JSON 字符串：

  ```json
  { "formData": { "field_table": [{ "col_related": "{\"relatedFormId\":\"f3\",\"relatedFormRecordId\":\"r10\"}" }] } }
  ```

- **修改**：同上，外层加 `"formDataId": "<记录ID>"`；清空该单元格传 `null`。

### 查询结果报文（RelatedTableIntable）

- **未验证**（样本未覆盖独立形态）：预期在 `records_data.formData.<明细字段>` 的行对象里以 JSON 字符串出现。
- 回写：使用行对象中的 JSON 字符串；服务端重建显示字段，**不自动按前端回填规则提交其他列**。

---

## 组件：TableList

### 提交报文（TableList）

- **新增**：

  ```json
  { "formData": { "field_table": [{ "col_text": "纸张", "col_qty": 2 }, { "col_text": "墨盒", "col_qty": 1 }] } }
  ```

- **修改**：同上，外层加 `"formDataId": "<记录ID>"`；**必须携带要保留的整组行**，服务端按整组覆盖；清空明细传 `[]`。

### 查询结果报文（TableList）

- `records_search.formDatas[]`（实测）：**嵌套元数据数组**，不能直接保存

  ```json
  { "name": "TableList", "valueType": "Array", "fieldValue": [[{ "id": "col_text", "name": "TextInput", "title": "单行文本", "valueType": "String", "fieldValue": "纸张" }]] }
  ```

- `records_data.formData`（实测）：**行对象数组**，可直接保存

  ```json
  { "field_table": [{ "col_text": "纸张", "col_qty": 2 }] }
  ```

- 回写：只用 `records_data` 形态；行内各列继续采用对应组件的值格式。

---

## 组件：ProcessIndex

### 提交报文（ProcessIndex）

- **新增**：

  ```json
  { "formData": { "field_process": [{ "id": "wf_instance_demo", "name": "示例审批流程", "startUser": { "id": "user_demo", "name": "示例用户" }, "createTime": "2026-11-05 10:00" }] } }
  ```

- **修改**：同上，外层加 `"formDataId": "<记录ID>"`。

### 查询结果报文（ProcessIndex）

- **未验证**（样本未覆盖）：预期 `valueType = "Array"`、`fieldValue` 为流程对象数组。
- 回写：`id` 是流程 `instanceId`；保留候选中的流程名称、发起人和时间。

---

## 组件：ConditionCalculation

### 提交报文（ConditionCalculation）

- **新增**：提交值**被忽略**（`value` / `adjustment` 都不作为保存值），可省略。
- **修改**：同上；服务端按模型配置重算。

示例形态（仅说明，写入无效）：`{ "field_condition": { "value": 128.5, "adjustment": true } }`

- 保存后进入原生**异步任务**；返回记录 ID ≠ 计算完成，用 `work_models_calctask_search` 跟进。

### 查询结果报文（ConditionCalculation）

- **未验证**（样本未覆盖）：预期 `valueType = "Object"`、`fieldValue` 为计算结果对象。
- 回写：省略该字段。

---

## 组件：CalcFormula

### 提交报文（CalcFormula）

- **新增**：提交值**被忽略**，可省略。
- **修改**：同上；服务端按当前可信字段值重新计算。

结果形态示例：`25`。

### 查询结果报文（CalcFormula）

- `records_search.formDatas[]`（实测）：`{ "name": "CalcFormula", "valueType": "Number", "fieldValue": "0.00" }`
- `records_data.formData`（实测）：字符串。
- 回写：省略该字段；需要展示时按字符串原样呈现。

---

## 组件：RelatedCalcFormula

### 提交报文（RelatedCalcFormula）

- **新增**：提交值**被忽略**，可省略。
- **修改**：同上；本表算术由服务端计算，跨表聚合由原生数据变更监听**异步回写**。

结果形态示例：`128.5`。

### 查询结果报文（RelatedCalcFormula）

- `records_search.formDatas[]`（实测）：`{ "name": "RelatedCalcFormula", "valueType": "Number", "fieldValue": "132" }`
- `records_data.formData`（实测）：字符串。
- 回写：省略该字段。

---

## 组件：SerialNumber

### 提交报文（SerialNumber）

- **新增**：提交值**被忽略**，由原生编号服务生成；省略。
- **修改**：提交值**被忽略**，保留原编号；省略。

结果形态示例：`"DEMO202611050001"`。

### 查询结果报文（SerialNumber）

- `records_search.formDatas[]`（实测）：`{ "name": "SerialNumber", "valueType": "String", "fieldValue": "202606001" }`
- `records_data.formData`（实测）：字符串。
- 回写：省略该字段。

---

## 组件：SpanLayout

### 提交报文（SpanLayout）

- **新增**：**不以布局 ID 包裹**；子字段定义在 `props.items`，业务值直接放到各子字段 ID。

  ```json
  { "formData": { "field_demo_name": "办公用品", "field_demo_quantity": 2 } }
  ```

- **修改**：同上，只带要改的子字段。

### 查询结果报文（SpanLayout）

- **不返回布局自身**：`formDatas[]` / `formData` 中只有子字段 ID，没有布局 ID。
- 回写：按子字段 ID 提交。

---

## 组件：OuterForm

### 提交报文（OuterForm）

- **新增**：`{ "formData": { "field_outer": { "innerFieldA": 1, "innerFieldB": "外部表单字段值" } } }`
- **修改**：同上，外层加 `"formDataId": "<记录ID>"`。

### 查询结果报文（OuterForm）

- **未验证**（样本未覆盖）：W15 组件表未单列该组件，仅在完整示例中出现。
- 回写：按对象形态；服务端支持范围未单独说明。

---

## 组件：TitleComponent

### 提交报文（TitleComponent）

- **新增**：**不承载业务值**，不提交该字段；仅用于展示标题。
- **修改**：同上。

### 查询结果报文（TitleComponent）

- **实测不返回**：`records_search.formDatas[]` / `records_data.formData` 中均不出现该组件的值。
- 回写：忽略。

> 该组件未出现在 W15 与 `form-saveData-format.md` 的组件表中，属于本规范补齐的布局 / 展示组件。

---

## 规则：服务端业务规则

1. **新增 / 修改同接口**：`formDataId` 省略 / `null` / 空字符串 = 新增；传已有主记录 ID = 修改；纯空白拒绝。
2. **仅普通表单**：`type=form`；流程模型必须走发起流程接口（W22 → `work_models_process_start`）。
3. **局部更新**：只处理本次 Map 中的业务字段；计算公式与条件计算按模型配置**重新计算**。明确清空需使用组件实际空值（`null` / `""` / `[]`），不能把未读取、脱敏或无权值当空值写回。明细数组提交需携带要保留的整组行。
4. **业务唯一键 `businessKey`**：由模型配置的一个或多个表单字段构成（数组 JSON）；编辑时排除自身记录。局部修改时，**适配层须合并数据库当前值后校验完整键**，避免原生校验因缺少键字段而提前返回。原生 ES 判重 ≠ 数据库唯一约束，并发与索引延迟风险需单独控制。
5. **前端规则不是服务端授权**：前端 `validate` 与联动规则不整体拦截保存，服务端不执行这些前端规则；但仍校验**必填、组件值、选项、格式、字段可写性、权限及业务唯一键**。模型 `Form.value` 不是本次记录值。
6. **计算组件提交值忽略**：流水号、计算公式、关联计算、条件计算的提交值均忽略，不因手工覆盖结果而拒绝保存；条件计算统一转自动模式，保存记录后创建任务并发 Kafka（用 D05 查询）。**返回记录 ID ≠ 异步计算完成。**
7. **事件与可见性**：普通模型新增 / 修改发布 `NormalFormDataSavedEvent`，法人同步由监听器按规则处理；ES 列表可见性受 Canal / 索引同步延迟影响。
8. **无乐观锁**：当前业务接口不提供记录原子并发版本；修改前应读取最新数据并明确覆盖风险，**不承诺乐观锁或端到端幂等**。

### 修改目标记录不存在

忽略本次修改，**不转为新增**，不写字段、不创建计算任务，返回空记录 ID。模型动作权限与现存记录的范围校验仍保留——**无权限不是忽略条件**。

---

## 规则：支持边界（P1 实现）

- 组件支持范围、文件来源有效期、批量限制与异步完成判定以该接口的 P1 实现说明为准。
- 当前实现**不执行**前端 JS 校验、联动规则或动态 HTTP 数据源。
- **签名（`SignPanel`）不能新增或修改**；动态 HTTP 选项、高级公式等未适配场景会**明确拒绝**。
- 不得把「受理成功」解释为后台全部处理完成。
- 真实环境鉴权、事务、异步任务与外部依赖仍需集成验收。

---

## 规则：响应与错误处理

### 成功响应

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| `code` | Integer | 框架业务状态码，正常为 `200` |
| `success` | Boolean | 框架响应是否成功 |
| `data` | String | 保存后的表单主记录 ID；新增生成 ID，修改返回 `formDataId`；**指定记录不存在时为空** |
| `msg` | String | 框架消息 |

```json
{
  "code": 200,
  "success": true,
  "data": "record_demo_001",
  "msg": "操作成功"
}
```

### 失败与异常

现行实现（2026-11-10）：service 层业务拒绝统一抛 `ServiceException`，由框架 `BladeRestExceptionTranslator` 返回 **HTTP 400 / `code=400` / `success=false` / 中文 `msg`**。业务权限、资源不可见、版本 / 状态冲突均遵循此约定；入口认证与 HTTP 传输故障由各自边界处理。

| 状态 | 说明 |
| --- | --- |
| 正常处理 | 返回框架 `R`；`code` / `success` / `msg` 表示本次调用结果 |
| 参数或业务校验失败 | 抛 `ServiceException` → HTTP 400 及 `R` 失败；`msg` 为安全业务说明 |
| 身份 / 权限失败 | MCP 适配层拒绝无效、跨租户或越权请求，**不泄露无权资源** |
| 服务或依赖异常 | 返回安全错误信息，**不返回堆栈、SQL 或凭据**；有写入副作用时先核对实际业务状态，**不能因超时自动重做** |

```json
{
  "code": 400,
  "success": false,
  "data": null,
  "msg": "请求参数或业务状态不符合要求"
}
```

---

## 规则：安全与鉴权

- 服务端从**当前用户可访问视图**核实动作权限及记录行范围；动作权限与数据范围须来自**同一获准视图**，不拼接不同视图的权限。
- 修改已有记录须按数据库复核**租户、模型、删除状态和业务限制**，不能直接透传不受信任的记录 ID。
- 权限视图只约束记录和动作，**不裁剪模型组件定义**。
- 新增复核 `create`；修改复核 `update` 及编辑时间限制；同时校验字段、引用候选及**附件归属**。
- 生产链路使用 **HTTPS**；全部示例均为虚构说明数据。

---

## 规则：调用前置依赖（MCP 侧）

组装 `formData` 前必须按顺序取到真实元数据，**不猜 ID、不猜候选**：

```text
work_models_list(appId)                        → formId、type（确认 form）
work_models_form_info(formId)                  → formItems[]: id / title / perm / props.format
  ├─ 需要组件清单/权限 → work_models_components(formId)
  ├─ UserPicker      → work_users_search（或 work_users_departments_list）
  ├─ DeptPicker      → work_departments_search
  ├─ LegalPicker     → work_legal_entities_search
  ├─ File/Image      → work_files_upload 先上传，再引用返回对象
  └─ RelatedTable    → work_models_components_related_records 取合法目标记录 ID
work_models_records_search(formId, authGroupId) → 修改场景取 formDataId、并发前最新值
work_models_records_save(formId, formData[, formDataId])
work_models_records_data(…)                     → 回读目标字段值（必做）
```

- `formItems[].id` 才是 `formData` 的键；`formItems[].name` 是组件类型；`formItems[].title` 才是中文名。
- `perm`：`E` 编辑 / `R` 只读 / `H` 隐藏；`R` / `H` 字段不应作为写入目标。
- 关联表单组件的 `fieldId` 必须是 `props.relatedForm.isRelatedForm = true` 的组件。

---

## 规则：写入检查清单

- [ ] 已确认模型 `formName` / `formId` / `type=form`
- [ ] 每个键都来自 `formItems[].id`，且该字段 `perm` 可写
- [ ] 修改场景带真实 `formDataId`（来自 `records_search` 的 `id`），未用空值试探
- [ ] 人员 / 部门 / 法人 / 关联记录使用真实候选对象，未只传姓名或编造 ID
- [ ] 文件 / 图片使用 `work_files_upload` 返回对象，未伪造 `url` / `id`
- [ ] 日期时间按该组件 `props.format` 格式化，未擅自转 ISO
- [ ] 多选、人员、文件等「单选也传数组」
- [ ] 数值字段已从查询的字符串转成 Number
- [ ] `RelatedTable` / `RelatedTableIntable` 传 JSON **字符串**，清空传 `null`
- [ ] `TableList` 使用 `records_data` 的行对象形态，且携带要保留的**整组行**
- [ ] `PhoneNumber` / `IdNumber` 未用查询的脱敏值回写
- [ ] 计算 / 流水号组件未试图写值，也未把受理成功当计算完成
- [ ] 未尝试写入 `SignPanel`
- [ ] 已向用户列出「模型 + 字段 + 记录 ID + 影响条数」并确认
- [ ] 写后已用 `work_models_records_data` 回读核对，未只凭 `code:200` 宣称成功

---

## 版本记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| v1.0（产品 26.10.1） | 2026-11-05 | 保存普通模型记录数据；请求、响应及逐组件值示例按现有前后端业务契约定义 |
| v1.0（产品 26.10.1） | 2026-11-23 | `formData` 调整为 `Map<String, Object>`，公开 Controller 使用标准 Validation；Swagger 与用户文档同步 31 字段完整示例；未扩大组件写入能力 |
| v1.0（产品 26.10.1） | 2026-11-23 | DTO 属性补充 Schema 示例，兼容 Knife4j 4.5.0 从属性生成请求示例；字段格式不变 |
| v1.0（产品 26.10.1） | 2026-11-25 | 修改目标记录不存在时忽略修改并返回空记录 ID，不转新增、不创建计算任务 |
| v1.0（产品 26.10.1） | 2026-11-26 | 自动生成及计算组件忽略提交值；流水号由原生生成，公式重新计算，条件计算转原生自动任务 |
| 本文件 | 2026-11-30 | 合并 W15 与 `form-saveData-format.md`，按组件分组重组；标注两份来源的清单差异与示例覆盖范围 |
| 本文件 | 2026-11-30 | 新增查询返回格式对照：基于「验证专用」应用 17 个表单的只读实测，记录数值字符串化、`TableList` / `RelatedTable` 查询形态差异、手机号 / 证件号脱敏与未覆盖组件 |
| 本文件 | 2026-11-30 | 布局重组：每个组件独立一级章节，统一按「提交报文（新增 / 修改）」与「查询结果报文」展开；补齐 `TitleComponent`，删除改为记录级说明 |
