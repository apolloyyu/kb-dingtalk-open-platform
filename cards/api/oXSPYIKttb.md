# 获取企业DING使用数据

doc_id: oXSPYIKttb
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/ding/get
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
- ding_usage_summary_request (DingUsageSummaryRequest, required): 请求对象。
- data_id (String, required): 日期标识。

## Returns
- optional: result(DingUsageSummaryResponse), ding_voip_cnt(Number), ding_call_cnt(Number), ding_sms_cnt(Number), ding_app_cnt(Number), ding_cnt(Number), ding_voip_user_cnt(Number), ding_call_user_cnt(Number), ding_sms_user_cnt(Number), ding_app_user_cnt(Number), ding_user_cnt(Number), errcode(Number), errmsg(String), request_id(String)

## Limits
- 最近1天发送DING数。
- 最近1天发送DING人数
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/enterprise-ding-quantity-statistics
updated_at: 2026-11-27 15:33:47
