# 获取企业部门聊天数据（部门维度）

doc_id: S2MfFUITvC
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/dept/chat/summary/list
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
- cursor (Number, required): 分页游标。首页请使用0，之后直接使用返回结果中next_cursor的值。
- size (Number, required): 分页大小，不超过100。

## Returns
- optional: result(Object), data(Object[]), send_message_avg_cnt(String), send_group_message_user_cnt(Number), send_single_message_user_cnt(Number), send_message_user_cnt(Number), group_message_cnt(Number), single_message_cnt(Number), message_cnt(Number), dept_name(String), dept_id(Number), group_send_file_message_cnt(String), next_cursor(Number), has_more(Boolean), errcode(Number), errmsg(String), request_id(String)

## Limits
- 分页大小，不超过100。
- 最近1天发消息数。
- 最近1天发送群文件数。
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/dingtalk-chat-information-in-key-accounts
updated_at: 2026-11-27 15:33:36
