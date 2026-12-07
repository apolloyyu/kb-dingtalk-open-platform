# 获取视频直播观看人员列表

doc_id: 4Y0vREKU5h
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/videolive/viewer/list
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
- request (GroupLiveViewerReq, required): 请求对象。
- openConversationId (String, required): 群标识ID，可以通过获取视频直播明细列表获得。
- cursor (Number, required): 分页游标。首页请使用0，之后直接使用返回结果中的next_cursor。
- live_uuid (String, required): 直播uuid。
- size (Number, required): 分页大小，不超过500。

## Returns
- optional: request_id(String), errcode(Number), errmsg(String), result(GroupLiveViewerPageResult), data(GroupLiveViewer[]), play_duration(Number), play_duration_min(String), play_record_duration(Number), play_record_duration_min(String), userid(String), has_more(Boolean), next_cursor(Number)

## Limits
- 分页大小，不超过500。
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/query-users-of-apsaravideo-live
updated_at: 2026-11-27 15:33:14
