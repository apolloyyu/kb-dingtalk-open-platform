# 获取视频直播明细列表

doc_id: 6nri4rfm21
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/videolive/detail/list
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
- request (VideoLiveDetailRequest, required): 请求参数对象。
- data_id (String, required): 日期标识。
- size (Number, required): 分页大小，不超过100。
- cursor (Number, required): 分页游标。 首页请使用0，之后直接使用返回结果中**next_cursor**的值**。**

## Returns
- optional: request_id(String), errcode(Number), errmsg(String), result(VideoLiveDetailResponse), has_more(Boolean), next_cursor(Number), data(VideoLiveDetailVo[]), openConversationId(String), group_name(String), group_user_count(Number), live_watch_count(Number), live_watch_duration(String), live_watch_end_time(String), live_watch_start_time(String), live_watch_title(String), live_watch_user_count(Number), userid(String), staff_name(String), uuid(String), dept_id(Number), dept_name(String), staff_job_num(String), live_watch_duration_min(String)

## Limits
- 分页大小，不超过100。
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/queries-the-details-list-of-apsaravideo-live
updated_at: 2026-11-27 15:33:11
