---
title: "获取企业DING使用数据"
source_url: "https://open.dingtalk.com/document/development/enterprise-ding-quantity-statistics"
namespace: "development"
slug: "enterprise-ding-quantity-statistics"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "历史文档（不推荐） > 数据目录 > 数据统计 > 企业其他数据统计 > 获取企业DING使用数据"
doc_id: "oXSPYIKttb"
updated_at: "2026-11-27 15:33:47"
---

> Source: https://open.dingtalk.com/document/development/enterprise-ding-quantity-statistics
> Path: 应用开发 / 服务端 API / 历史文档（不推荐） > 数据目录 > 数据统计 > 企业其他数据统计 > 获取企业DING使用数据
> Updated: 2026-11-27 15:33:47

# 获取企业DING使用数据

调用本接口查询企业各类DING的使用情况。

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

**请求地址**：`https://oapi.dingtalk.com/topapi/kac/datav/ding/get`

## Query参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| access\_token | String | 是 | 30c9a84136943eaxxxx | 调用该接口的应用凭证，通过[获取企业内部应用的access\_token](1456-obtain-orgapp-token.md)接口获取。 |

## Body参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| ding\_usage\_summary\_request | DingUsageSummaryRequest | 是 |  | 请求对象。 |
| data\_id | String | 是 | 20200729 | 日期标识。 |

## 返回参数

| 名称 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- |
| result | DingUsageSummaryResponse |  | 返回结果。 |
| ding\_voip\_cnt | Number | 1 | 最近一天发送语音DING数。 |
| ding\_call\_cnt | Number | 2 | 最近一天发送电话DING数。 |
| ding\_sms\_cnt | Number | 3 | 最近一天发送短信DING数。 |
| ding\_app\_cnt | Number | 4 | 最近一天发送应用DING数。 |
| ding\_cnt | Number | 10 | 最近1天发送DING数。 |
| ding\_voip\_user\_cnt | Number | 3 | 最近一天发送语音DING人数。 |
| ding\_call\_user\_cnt | Number | 5 | 最近一天发送电话DING人数。 |
| ding\_sms\_user\_cnt | Number | 2 | 最近一天发送短信DING人数。 |
| ding\_app\_user\_cnt | Number | 1 | 最近一天发送应用DING人数。 |
| ding\_user\_cnt | Number | 10 | 最近1天发送DING人数 |
| errcode | Number | 0 | 返回码。 |
| errmsg | String | ok | 返回码描述。 |
| request\_id | String | er9sv4zsvs0b | 请求ID。 |

## 示例

**请求示例（HTTP）**

```
POST https://oapi.dingtalk.com/topapi/kac/datav/ding/get?access_token=ACCESS_TOKEN
```

请求正文

```
{
  "ding_usage_summary_request":{
    "data_id":"20200729"
  }
}
```

**请求示例（JAVA SDK）**

```
DingTalkClient client = new DefaultDingTalkClient("https://oapi.dingtalk.com/topapi/kac/datav/ding/get");
OapiKacDatavDingGetRequest req = new OapiKacDatavDingGetRequest();
DingUsageSummaryRequest obj1 = new DingUsageSummaryRequest();
obj1.setDataId("20200729");
req.setDingUsageSummaryRequest(obj1);
OapiKacDatavDingGetResponse rsp = client.execute(req, access_token);
System.out.println(rsp.getBody());
```

**返回示例**

```
{
  "errcode": 0,
  "result": {
    "ding_app_cnt": 29,
    "ding_app_user_cnt": 13,
    "ding_call_cnt": 2,
    "ding_call_user_cnt": 2,
    "ding_cnt": 34,
    "ding_sms_cnt": 3,
    "ding_sms_user_cnt": 3,
    "ding_user_cnt": 16,
    "ding_voip_cnt": 0,
    "ding_voip_user_cnt": 0
  },
  "request_id": "er9sv4zsvs0b"
}
```
