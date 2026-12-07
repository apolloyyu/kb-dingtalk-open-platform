# 获取企业某天的所有部门电话会议统计列表

doc_id: Y8EboHPtg6
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/dept/telconf/list
api_version: v1-oapi
app_types: not_stated
permissions: not_stated

## Request headers
- none

## Path params
- none

## Query params
- access_token (String, required): 调用该接口的应用凭证，通过获取企业内部应用的access_token接口获取。

## Body
- request (TelConferenceSummaryRequest, required): 请求对象。
- data_id (String, required): 日期标识。
- size (Number, required): 分页大小，不超过100。
- cursor (Number, required): 分页游标。首页请使用0，之后直接使用返回结果中next_cursor的值。

## Returns
- optional: request_id(String), errcode(Number), errmsg(String), result(TelConferenceDeptSummaryResponse), data(TelConferenceDeptSummaryVo[]), dept_id(Number), dept_name(String), join_count(Number), start_avg_len_min(String), start_count(Number), start_len_min(String), has_more(Boolean), next_cursor(Number)

## Limits
- 分页大小，不超过100。
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/major-customer-department-dimension-teleconference-statistics
updated_at: 2026-11-27 15:33:28
