---
title: "获取企业视频会议明细列表"
source_url: "https://open.dingtalk.com/document/development/video-conference-details-for-key-accounts"
namespace: "development"
slug: "video-conference-details-for-key-accounts"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "历史文档（不推荐） > 数据目录 > 数据统计 > 视频会议统计 > 获取企业视频会议明细列表"
doc_id: "HFVQumOQum"
updated_at: "2026-11-27 15:33:24"
---

> Source: https://open.dingtalk.com/document/development/video-conference-details-for-key-accounts
> Path: 应用开发 / 服务端 API / 历史文档（不推荐） > 数据目录 > 数据统计 > 视频会议统计 > 获取企业视频会议明细列表
> Updated: 2026-11-27 15:33:24

# 获取企业视频会议明细列表

调用本接口获取企业视频会议明细列表。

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

**请求地址**：`https://oapi.dingtalk.com/topapi/kac/datav/videoconf/detail/list`

## Query参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| access\_token | String | 是 | 30c9a84136943eaxxxx | 调用该接口的应用凭证，通过[获取企业内部应用的access\_token](1456-obtain-orgapp-token.md)接口获取。 |

## Body参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| request | McsSummaryRequest | 是 |  | 请求对象。 |
| data\_id | String | 是 | 20200720 | 日期标识。 |
| size | Number | 是 | 100 | 分页大小，不超过100。 |
| cursor | Number | 是 | 0 | 分页游标。首页请使用0，之后直接使用返回结果中next\_cursor的值。 |

## 返回参数

| 名称 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- |
| request\_id | String | y5y97n19y5pl | 请求ID。 |
| errcode | Number | 0 | 返回码。 |
| errmsg | String | ok | 返回码描述。 |
| result | McsDetailResponse |  | 返回结果。 |
| data | McsDetailVo[] |  | 视频会议及详情列表。 |
| conf\_id | String | 112333 | 会议id。 |
| conf\_len\_min | String | 4 | 会议时长，单位分钟。 |
| dept\_id | Number | 12 | 发起人部门id。 |
| dept\_name | String | 技术部 | 发起人部门。 |
| end\_time | String | 2020-07-20 10:54:03 | 会议结束时间。 |
| join\_user\_count | Number | 102 | 参与人数。 |
| userid | String | 123 | 员工userid。 |
| staff\_job\_num | String | 1001 | 发起人工号。 |
| staff\_name | String | 测试用户 | 发起人姓名。 |
| start\_time | String | 2020-07-20 10:50:03 | 会议开始时间。 |
| has\_more | Boolean | false | 是否有更多数据。 |
| next\_cursor | Number | 100 | 下一次请求的分页游标。 |

## 示例

**请求示例（HTTP）**

```
POST https://oapi.dingtalk.com/topapi/kac/datav/videoconf/detail/list?access_token=ACCESS_TOKEN
```

请求正文

```
{
  "request":{
    "cursor":0,
    "size":100,
    "data_id":"20200720"
  }
}
```

**请求示例（JAVA SDK）**

```
DingTalkClient client = new DefaultDingTalkClient("https://oapi.dingtalk.com/topapi/kac/datav/videoconf/detail/list");
OapiKacDatavVideoconfDetailListRequest req = new OapiKacDatavVideoconfDetailListRequest();
McsSummaryRequest obj1 = new McsSummaryRequest();
obj1.setDataId("20200720");
obj1.setSize(100L);
obj1.setCursor(0L);
req.setRequest(obj1);
OapiKacDatavVideoconfDetailListResponse rsp = client.execute(req, access_token);
System.out.println(rsp.getBody());
```

**返回示例**

```
{
  "errcode":0,
  "request_id": "xsrzau3z0ymt",
  "result":{
    "data":[
      {
        "conf_id":"112333",
        "conf_len_min":"4",
        "dept_id":12,
        "dept_name":"技术部",
        "end_time":"2020-07-20 10:54:03",
        "join_user_count":102,
        "userid":"123",
        "staff_job_num":"1001",
        "staff_name":"测试用户",
        "start_time":"2020-07-20 10:50:03"
      }
    ],
    "has_more":false,
    "next_cursor":100
  }
}
```
