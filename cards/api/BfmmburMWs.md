# 获取个人或部门钉钉运动数据

doc_id: BfmmburMWs
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/health/stepinfo/list
api_version: v1-oapi
app_types: not_stated
permissions: not_stated

## Request headers
- none

## Path params
- none

## Query params
- access_token (String, required): 调用服务端API的应用凭证。 - 企业内部应用可通过获取企业内部应用的access_token接口获取。 - 第三方企业应用可通过服务商获取第三方应用授权企业的access_token接口获取。

## Body
- type (Number, required): 获取数据类型。 - **0**：获取用户步数 - **1**：获取部门步数
- object_id (String, required): 查询的用户userId或部门ID。 - 当type为1，输入部门ID - 当type为0，输入userId
- stat_dates (String, required): 时间列表，时间格式是YYYYMMDD，多个日期之间使用英文逗号分割。 **[!NOTE]** 最多可以查询31天的数据。

## Returns
- optional: errcode(Number), request_id(String), stepinfo_list(BasicStepInfoVo[]), stat_date(Number), step_count(Number)

## Limits
- 时间列表，时间格式是YYYYMMDD，多个日期之间使用英文逗号分割。 **[!NOTE]** 最多可以查询31天的数据。
- 调用本接口，查询用户个人或企业部门每天的钉钉运动步数，最多可以查询31天的数据。
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/queries-individual-or-department-dingtalk-exercise-steps
updated_at: 2026-11-27 15:32:24
