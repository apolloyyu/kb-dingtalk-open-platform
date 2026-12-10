---
title: "获取个人或部门钉钉运动数据"
source_url: "https://open.dingtalk.com/document/development/queries-individual-or-department-dingtalk-exercise-steps"
namespace: "development"
slug: "queries-individual-or-department-dingtalk-exercise-steps"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "历史文档（不推荐） > 企业文化 > 获取个人或部门钉钉运动数据"
doc_id: "BfmmburMWs"
updated_at: "2026-11-27 15:32:24"
---

> Source: https://open.dingtalk.com/document/development/queries-individual-or-department-dingtalk-exercise-steps
> Path: 应用开发 / 服务端 API / 历史文档（不推荐） > 企业文化 > 获取个人或部门钉钉运动数据
> Updated: 2026-11-27 15:32:24

# 获取个人或部门钉钉运动数据

调用本接口，查询用户个人或企业部门每天的钉钉运动步数，最多可以查询31天的数据。

> **[!IMPORTANT]**
>
> 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个[数据资产类OpenAPI](../../07-数据资产/01-fIz0pQ6X4y-平台介绍/0006-data-asset-interface-adjustment-description-1.md) 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。
>
> 本接口仅保持现有功能，不再新增支持其他能力，说明如下：
>
> - **未接入用户**：请直接使用[钉钉数据资产平台](../../07-数据资产/01-fIz0pQ6X4y-平台介绍/0001-dataopen-overview.md)获取数据服务。
> - **已接入用户**：请评估业务情况，逐步切换至钉钉数据资产平台。

## **调用条件**

调用本接口需要满足以下条件：

1. 用户需要加入当前企业排行榜：调用[查询用户是否参与企业步数排行榜](0998-check-whether-dingtalk-is-enabled.md)查看用户是否加入企业排行榜。
2. 用户需要打开手机钉钉客户端，运动数据会从端上同步，调用本接口才可以获取到运动数据。

## 权限

服务端API是以应用维度授权的，在调用接口前，确保已经为应用添加了接口权限。

| 应用类型 | 是否支持调用 | 权限申请方式 | API Explorer调试 |
| --- | --- | --- | --- |
| 企业内部应用 | 是 | **[!NOTE]**  不支持新增 | — |
| 第三方企业应用 | 是 | — |
| 第三方个人应用 | 否 | — |

## 基本信息

**请求方式**：POST

**请求地址**：`https://oapi.dingtalk.com/topapi/health/stepinfo/list`

## Query参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| access\_token | String | 是 | 6d1bxxxx | 调用服务端API的应用凭证。   - 企业内部应用可通过[获取企业内部应用的access\_token](1456-obtain-orgapp-token.md)接口获取。 - 第三方企业应用可通过[服务商获取第三方应用授权企业的access\_token](1458-obtain-isvapp-token.md)接口获取。 |

## Body参数

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| type | Number | 是 | 1 | 获取数据类型。   - **0**：获取用户步数 - **1**：获取部门步数 |
| object\_id | String | 是 | 1 | 查询的用户userId或部门ID。   - 当type为1，输入部门ID - 当type为0，输入userId |
| stat\_dates | String | 是 | 20180101,20180102 | 时间列表，时间格式是YYYYMMDD，多个日期之间使用英文逗号分割。  **[!NOTE]**  最多可以查询31天的数据。 |

## 返回参数

| 名称 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- |
| errcode | Number | 0 | 返回码。 |
| request\_id | String | wicoimr4luya | 请求ID。 |
| stepinfo\_list | BasicStepInfoVo[] |  | 步数列表。 |
| stat\_date | Number | 20200907 | 统计的时间。 |
| step\_count | Number | 5013 | 步数。 |

## 示例

**请求示例（HTTP）**

```
POST https://oapi.dingtalk.com/topapi/health/stepinfo/list?access_token=ACCESS_TOKEN
```

请求正文

```
{
  "stat_dates":"20200907,20200908",
  "type":0,
  "object_id":"manager4220"
}
```

**请求示例（JAVA SDK）**

```
DingTalkClient client = new DefaultDingTalkClient("https://oapi.dingtalk.com/topapi/health/stepinfo/list");
OapiHealthStepinfoListRequest req = new OapiHealthStepinfoListRequest();
req.setType(0L);
req.setObjectId("manager4220");
req.setStatDates("20200907,20200908");
OapiHealthStepinfoListResponse rsp = client.execute(req, access_token);
System.out.println(rsp.getBody());
```

```
{
  "errcode": 0,
  "stepinfo_list": [
    {
      "stat_date": 20200907,
      "step_count": 15013
    },
    {
      "stat_date": 20200908,
      "step_count": 12358
    }
  ],
  "request_id": "14zrgef5j219v"
}
```
