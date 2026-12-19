# 获取打卡结果

doc_id: Ai0FqxfGGB
completeness: full
archived: false
method: POST
endpoint: https://oapi.dingtalk.com/attendance/list
api_version: v1-oapi
app_types: 企业内部应用, 第三方企业应用
permissions: qyapi_base

## Request headers
- none

## Path params
- none

## Query params
- access_token (String, required): 调用该API的应用凭证。 - 企业内部应用，通过获取企业内部应用的access_token接口获取。 - 第三方企业应用，通过获取第三方企业的access_token接口获取。

## Body
- workDateFrom (String, required): 查询考勤打卡记录的起始工作日。格式 yyyy-MM-dd HH:mm:ss，HH:mm:ss 可用 00:00:00，返回此日期 0 点到 24 点的结果。 例如，参数传"2021-12-01 10:00"，获取的是12月1日一整天的考勤结果。 **[!IMPORTANT]** workDateFrom 与 workDateTo 相隔最多 7 天（含 7 天）。
- workDateTo (String, required): 查询考勤打卡记录的结束工作日，格式同上。 例如，参数传"2021-12-01 19:00"，获取的是12月1日一整天的考勤结果。 **[!IMPORTANT]** 与 workDateFrom 相隔最多 7 天（含 7 天）。
- userIdList (String[], required): 员工在企业内的userId列表，最多50个值。 **[!IMPORTANT]** 务必确保 userId 正确，否则获取信息为空。
- offset (Number, required): 获取考勤数据的起始点。第一次传 0，若还有多余数据，下次传之前的 offset+limit，0、1、2...依次递增。
- limit (Number, required): 表示获取考勤数据的条数，最大值50。
- optional: isI18n(Boolean)

## Returns
- optional: recordresult(Recordresult[]), sourceType(String), baseCheckTime(Date), userCheckTime(Date), procInstId(String), approveId(Number), locationResult(String), timeResult(String), checkType(String), userId(String), workDate(Date), recordId(Number), planId(Number), groupId(Number), id(Number), timeZoneId(String), hasMore(Boolean), errmsg(String), errcode(Number)

## Limits
- 查询考勤打卡记录的起始工作日。格式 yyyy-MM-dd HH:mm:ss，HH:mm:ss 可用 00:00:00，返回此日期 0 点到 24 点的结果。 例如，参数传"2021-12-01 10:00"，获取的是12月1日一整天的考勤结果。 **[!IMPORTANT]** workDateFrom 与 workDateTo 相隔最多 7 天（含 7 天）。
- 查询考勤打卡记录的结束工作日，格式同上。 例如，参数传"2021-12-01 19:00"，获取的是12月1日一整天的考勤结果。 **[!IMPORTANT]** 与 workDateFrom 相隔最多 7 天（含 7 天）。
- 员工在企业内的userId列表，最多50个值。 **[!IMPORTANT]** 务必确保 userId 正确，否则获取信息为空。
- 表示获取考勤数据的条数，最大值50。
- 关联的审批实例 ID，当该字段非空时，表示打卡记录与请假、加班等审批有关。 **[!NOTE]** 字段语义与用途： - **单值字段**：每条打卡结果最多返回一个关联审批单，返回的是「该条考勤结果实际关联的审批」，**不是同一时间段内全部审批的列表**。 - **有值时用途**：它是 OA 审批流程实例 ID，可用于查询审批表单、审批状态、操作记录等。 - **为空时**：由卡点关联规则决定，不能据此认定审批未生效。
- 关联的审批 ID，当该字段非空时，表示打卡记录与请假、加班等审批有关。 **[!NOTE]** 字段语义与用途： - **单值字段**：与`procInstId`一样是单值，每条打卡结果最多关联一个审批。 - **有值时用途**：用于标识考勤关联，不能代替流程实例 ID（procInstId），可用于假勤审批相关接口。 - 不要与「通知审批通过/撤销」中的外部自定义 `approve_id` 混用。

source_url: https://open.dingtalk.com/document/development/open-attendance-clock-in-data
updated_at: 2026-12-18 17:59:33
