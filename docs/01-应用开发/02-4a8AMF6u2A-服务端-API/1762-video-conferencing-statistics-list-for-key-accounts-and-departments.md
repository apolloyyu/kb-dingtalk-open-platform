---
title: "获取企业某天的所有部门视频会议统计数据"
source_url: "https://open.dingtalk.com/document/development/video-conferencing-statistics-list-for-key-accounts-and-departments"
namespace: "development"
slug: "video-conferencing-statistics-list-for-key-accounts-and-departments"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "历史文档（不推荐） > 数据目录 > 数据统计 > 视频会议统计 > 获取企业某天的所有部门视频会议统计数据"
doc_id: "BWLjsDiRc0"
updated_at: "2026-11-27 15:33:23"
---

> Source: https://open.dingtalk.com/document/development/video-conferencing-statistics-list-for-key-accounts-and-departments
> Path: 应用开发 / 服务端 API / 历史文档（不推荐） > 数据目录 > 数据统计 > 视频会议统计 > 获取企业某天的所有部门视频会议统计数据
> Updated: 2026-11-27 15:33:23

# 获取企业某天的所有部门视频会议统计数据

调用本接口查询企业在某天各部门视频会议统计列表。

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

**请求地址**：`https://oapi.dingtalk.com/topapi/kac/datav/dept/videoconf/list`

## Query参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| access\_token | String | 是 | 30c9a84136943eaxxxx | 调用该接口的应用凭证，通过[获取企业内部应用的access\_token](1456-obtain-orgapp-token.md)接口获取。 |

## Body参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| request | McsSummaryRequest | 是 |  | 请求参数对象。 |
| data\_id | String | 是 | 20200715 | 日期标识。 |
| size | Number | 是 | 100 | 分页大小，不超过100。 |
| cursor | Number | 是 | 0 | 分页游标，首页请使用0，之后直接使用返回结果中next\_cursor的值。 |

## 返回参数

| 名称 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- |
| errcode | Number | 0 | 返回码。 |
| errmsg | String | ok | 返回码描述。 |
| result | McsDeptSummaryResponse |  | 返回详情。 |
| data | McsDeptSummaryVo[] |  | 视频会议统计列表。 |
| dept\_id | Number | 100 | 部门id。 |
| dept\_name | String | 技术部 | 部门名称。 |
| join\_count | Number | 1024 | 参与人次。 |
| start\_avg\_len\_min | String | 100.023 | 平均时长，单位分钟。 |
| start\_count | Number | 100 | 发起会议次数。 |
| start\_len\_min | String | 50.23 | 发起会议总时长，单位分钟。 |
| has\_more | Boolean | false | 是否还有更多数据。 |
| next\_cursor | Number | 0 | 下一次请求的分页游标。 |

## 示例

**请求示例（HTTP）**

```
POST https://oapi.dingtalk.com/topapi/kac/datav/dept/videoconf/list?access_token=ACCESS_TOKEN
```

请求正文

```
{
  "request":{
    "cursor":0,
    "size":100,
    "data_id":"20201202"
  }
}
```

**请求示例（JAVA SDK）**

```
DingTalkClient client = new DefaultDingTalkClient("https://oapi.dingtalk.com/topapi/kac/datav/dept/videoconf/list");
OapiKacDatavDeptVideoconfListRequest req = new OapiKacDatavDeptVideoconfListRequest();
McsSummaryRequest obj1 = new McsSummaryRequest();
obj1.setDataId("20201202");
obj1.setSize(100L);
obj1.setCursor(0L);
req.setRequest(obj1);
OapiKacDatavDeptVideoconfListResponse rsp = client.execute(req, access_token);
System.out.println(rsp.getBody());
```

**返回示例**

```
{
  "errcode": 0,
  "result": {
    "next_cursor": 0,
    "data": [
      {
        "start_len_min": "50.23",
        "start_avg_len_min": "100.023",
        "dept_name": "技术部",
        "join_count": "1024",
        "dept_id": 100,
        "start_count": 100
      }
    ],
    "has_more": false
  },
  "request_id": "14bi2dzcz92s"
}
```
