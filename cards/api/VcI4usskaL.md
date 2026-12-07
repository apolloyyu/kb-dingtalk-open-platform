# 获取企业聊天数据

doc_id: VcI4usskaL
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/chat/summary/get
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
- request (ImSummaryRequest, required): 请求对象。
- data_id (String, required): 日期标识。

## Returns
- optional: request_id(String), errcode(Number), errmsg(String), result(Object), group_chat_user_count(Number), message_total_count(Number), message_user_count(Number), chat_user_count(Number), group_count(Number), new_group_count(Number), active_group_count(Number), group_message_count(Number), single_message_count(Number), message_avg_count(String), group_send_file_message_count(String)

## Limits
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/chat-data-statistics-query-for-key-accounts
updated_at: 2026-11-27 15:33:35
