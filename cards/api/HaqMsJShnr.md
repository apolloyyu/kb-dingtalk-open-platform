# 获取企业某天的视频会议统计数据

doc_id: HaqMsJShnr
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/v2/datav/videoconf/get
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
- request (McsSummaryRequest, required): 请求对象。
- data_id (String, required): 日期标识。

## Returns
- optional: errcode(Number), errmsg(String), result(McsSummaryResponse), join_video_conf_len(Number), join_video_conf_secc_usr_cnt(Number), join_video_conf_secc_usr_num(Number), join_video_conf_usr_cnt(Number), start_video_conf_cnt(Number), start_video_conf_secc_cnt(Number), start_video_conf_usr_num(Number), video_conf_ave_usr_num(Number), join_video_conf_len_min(String), start_video_conf_len_min(String)

## Limits
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/video-conferencing-statistics-query-v2-for-key-accounts
updated_at: 2026-11-27 15:33:21
