# 获取企业视频直播统计数据

doc_id: d2BDDoDaIZ
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/videolive/get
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
- param_video_live_summary_request (VideoLiveSummaryRequest, required): 请求参数对象。
- data_id (String, required): 日期标识。

## Returns
- optional: request_id(String), errcode(Number), errmsg(String), result(VideoLiveSummaryResponse), live_launch_succ5min_cnt(Number), live_launch_succ_cnt(Number), live_play_cnt(Number), live_play_user_cnt(Number), live_succ_time_len(String), max_user_cnt(Number), watch_group_live_user_cnt(Number)

## Limits
- 成功发起5分钟直播次数。
- 观看人数最多直播的观看人数。
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/query-live-streaming-statistics
updated_at: 2026-11-27 15:33:19
