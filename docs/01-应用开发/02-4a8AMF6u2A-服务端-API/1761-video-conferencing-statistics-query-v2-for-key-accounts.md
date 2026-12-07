---
title: "获取企业某天的视频会议统计数据"
source_url: "https://open.dingtalk.com/document/development/video-conferencing-statistics-query-v2-for-key-accounts"
namespace: "development"
slug: "video-conferencing-statistics-query-v2-for-key-accounts"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "历史文档（不推荐） > 数据目录 > 数据统计 > 视频会议统计 > 获取企业某天的视频会议统计数据"
doc_id: "HaqMsJShnr"
updated_at: "2026-11-27 15:33:21"
---

> Source: https://open.dingtalk.com/document/development/video-conferencing-statistics-query-v2-for-key-accounts
> Path: 应用开发 / 服务端 API / 历史文档（不推荐） > 数据目录 > 数据统计 > 视频会议统计 > 获取企业某天的视频会议统计数据
> Updated: 2026-11-27 15:33:21

# 获取企业某天的视频会议统计数据

调用本接口获取企业在某一天的视频会议统计数据。

> **[!IMPORTANT]**
>
> 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个[数据资产类OpenAPI](../../07-数据资产/01-fIz0pQ6X4y-平台介绍/0006-data-asset-interface-adjustment-description-1.md) 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。
>
> 本接口仅保持现有功能，不再新增支持其他能力，说明如下：
>
> - **未接入用户**：请直接使用[钉钉数据资产平台](../../07-数据资产/01-fIz0pQ6X4y-平台介绍/0001-dataopen-overview.md)获取数据服务。
> - **已接入用户**：请评估业务情况，逐步切换至钉钉数据资产平台。

## 权限

服务端API是以应用维度授权的，在调用接口前，确保已经为应用添加了接口权限。

| 应用类型 | 是否支持调用 | 权限申请方式 | API Explorer调试 |
| --- | --- | --- | --- |
| 企业内部应用 | 是 | **[!NOTE]**  不支持新增 | — |
| 第三方企业应用 | 否 | — |
| 第三方个人应用 | 否 | — |

## 基本信息

**请求方式**：POST

**请求地址**：`https://oapi.dingtalk.com/topapi/kac/v2/datav/videoconf/get`

## Query参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| access\_token | String | 是 | 30c9a84136943eaxxxx | 调用该接口的应用凭证，通过[获取企业内部应用的access\_token](1456-obtain-orgapp-token.md)接口获取。 |

## Body参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| request | McsSummaryRequest | 是 |  | 请求对象。 |
| data\_id | String | 是 | 20200709 | 日期标识。 |

## 返回参数

| 名称 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- |
| errcode | Number | 0 | 返回码。 |
| errmsg | String | ok | 返回码描述。 |
| result | McsSummaryResponse |  | 返回结果对象。 |
| join\_video\_conf\_len | Number | 1000 | 视频会议企业的累积消耗时长，单位毫秒。  即参会者入会总时长，且算到发起企业上。 |
| join\_video\_conf\_secc\_usr\_cnt | Number | 2 | 视频会议成功参与人次。 |
| join\_video\_conf\_secc\_usr\_num | Number | 3 | 视频会议成功参与用户数。 |
| join\_video\_conf\_usr\_cnt | Number | 4 | 参与视频会议用户数。 |
| start\_video\_conf\_cnt | Number | 5 | 视频会议发起次数。 |
| start\_video\_conf\_secc\_cnt | Number | 6 | 成功发起视频会议数。 |
| start\_video\_conf\_usr\_num | Number | 7 | 视频会议发起用户数。 |
| video\_conf\_ave\_usr\_num | Number | 8 | 视频会议平均每通参与人次。 |
| join\_video\_conf\_len\_min | String | 10.23 | 视频会议企业的累积消耗时长，单位分钟。 |
| start\_video\_conf\_len\_min | String | 10.32 | 成功发起视频会议时长，单位分钟。 |

## 示例

**请求示例（HTTP）**

```
POST https://oapi.dingtalk.com/topapi/kac/v2/datav/videoconf/get?access_token=ACCESS_TOKEN
```

请求正文

```
{
  "request":{
    "data_id":"20201202"
  }
}
```

**请求示例（JAVA SDK）**

```
DingTalkClient client = new DefaultDingTalkClient("https://oapi.dingtalk.com/topapi/kac/v2/datav/videoconf/get");
OapiKacV2DatavVideoconfGetRequest req = new OapiKacV2DatavVideoconfGetRequest();
McsSummaryRequest obj1 = new McsSummaryRequest();
obj1.setDataId("20201202");
req.setRequest(obj1);
OapiKacV2DatavVideoconfGetResponse rsp = client.execute(req, access_token);
System.out.println(rsp.getBody());
```

**返回示例**

```
{
  "errcode": 0,
  "result": {
    "join_video_conf_len": 0,
    "join_video_conf_len_min": "0.0",
    "join_video_conf_secc_usr_cnt": 0,
    "join_video_conf_secc_usr_num": 0,
    "join_video_conf_usr_cnt": 0,
    "start_video_conf_cnt": 0,
    "start_video_conf_len_min": "0.0",
    "start_video_conf_secc_cnt": 0,
    "start_video_conf_usr_num": 0,
    "video_conf_ave_usr_num": 0
  },
  "request_id": "wckmrmgqwgth"
}
```
