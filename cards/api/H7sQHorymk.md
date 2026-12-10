# 统计企业活跃用户

doc_id: H7sQHorymk
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/dau/summary/get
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
- request (DauSummaryRequest, required): 请求对象。
- data_id (String, required): 日期标识。

## Returns
- optional: request_id(String), errcode(Number), errmsg(String), result(DauSummaryResponse), daily_active_users(Number), activated_count(Number), contacts_count(Number), chat_user_count(Number), app_active_users(Number), pc_active_users(Number)

## Limits
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/query-for-dau-statistics
updated_at: 2026-11-27 15:33:41
