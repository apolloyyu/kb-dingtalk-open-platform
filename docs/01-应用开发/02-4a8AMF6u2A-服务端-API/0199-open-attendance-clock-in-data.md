---
title: "获取打卡结果"
source_url: "https://open.dingtalk.com/document/development/open-attendance-clock-in-data"
namespace: "development"
slug: "open-attendance-clock-in-data"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "考勤 > 考勤打卡 > 获取打卡结果"
doc_id: "Ai0FqxfGGB"
updated_at: "2026-12-18 17:59:33"
---

> Source: https://open.dingtalk.com/document/development/open-attendance-clock-in-data
> Path: 应用开发 / 服务端 API / 考勤 > 考勤打卡 > 获取打卡结果
> Updated: 2026-12-18 17:59:33

# 获取打卡结果

调用本接口，获取企业内员工的实际打卡结果。

## **接口调用说明**

- 本接口不支持查询半年以前的数据。
- 如果需要获取打卡详细数据（例如打卡位置），可使用[获取打卡详情](0200-attendance-clock-in-record-is-open.md)接口。
- 考勤信息同步可能会出现延迟，可稍后再试。
- **如果当天用户有排班但没有打卡操作，本接口会返回当天排班的卡点信息，不会返回空。**

例如，企业给一个员工设定的排班是上午9点和下午6点各打一次卡，即使员工在这期间打了多次，本接口也只会返回两条记录，包括上午的打卡结果和下午的打卡结果。

![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/7685238471/p961023.png)

## **请求**

| **基本信息** | |
| --- | --- |
| HTTP URL | https://oapi.dingtalk.com/attendance/list |
| HTTP Method | POST |
| 支持的应用类型 | appType-企业内部应用appType-第三方企业应用 |
| 权限要求 | permission-qyapi\_base-调用企业API时需要具备的基本权限 |

### **查询参数**

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| access\_token | String | 是 | 6d1bxxxx | 调用该API的应用凭证。   - 企业内部应用，通过[获取企业内部应用的access\_token](1454-obtain-orgapp-token.md)接口获取。 - 第三方企业应用，通过[获取第三方企业的access\_token](1456-obtain-isvapp-token.md)接口获取。 |

### **请求体**

| 名称 | 类型 | 是否必填 | 示例值 | 描述 |
| --- | --- | --- | --- | --- |
| workDateFrom | String | 是 | 2020-11-07 08:00:00 | 查询考勤打卡记录的起始工作日。格式 yyyy-MM-dd HH:mm:ss，HH:mm:ss 可用 00:00:00，返回此日期 0 点到 24 点的结果。  例如，参数传"2021-12-01 10:00"，获取的是12月1日一整天的考勤结果。  **[!IMPORTANT]**  workDateFrom 与 workDateTo 相隔最多 7 天（含 7 天）。 |
| workDateTo | String | 是 | 2020-11-11 08:00:00 | 查询考勤打卡记录的结束工作日，格式同上。  例如，参数传"2021-12-01 19:00"，获取的是12月1日一整天的考勤结果。  **[!IMPORTANT]**  与 workDateFrom 相隔最多 7 天（含 7 天）。 |
| userIdList | String[] | 是 | ["manager4220"] | 员工在企业内的userId列表，最多50个值。  **[!IMPORTANT]**  务必确保 userId 正确，否则获取信息为空。 |
| offset | Number | 是 | 0 | 获取考勤数据的起始点。第一次传 0，若还有多余数据，下次传之前的 offset+limit，0、1、2...依次递增。 |
| limit | Number | 是 | 50 | 表示获取考勤数据的条数，最大值50。 |
| isI18n | Boolean | 否 | true | 是否为海外企业使用：   - **true**：海外平台使用 - **false**（默认）：国内平台使用 |

### **请求示例**

curl

```
curl -X POST "https://oapi.dingtalk.com/attendance/list" \
-H 'Content-Type:application/x-www-form-urlencoded;charset=utf-8' \
-d 'access_token=713b06xxxxd4cbdf4' \
-d 'isI18n=true' \
-d 'limit=100' \
-d 'offset=0' \
-d 'userIdList=1' \
-d 'workDateFrom=yyyy-MM-dd+hh%3Amm%3Ass' \
-d 'workDateTo=yyyy-MM-dd+hh%3Amm%3Ass'
```

Java

```
DingTalkClient client = new DefaultDingTalkClient("https://oapi.dingtalk.com/attendance/list");
OapiAttendanceListRequest req = new OapiAttendanceListRequest();
req.setWorkDateFrom("2020-11-07 08:00:00");
req.setWorkDateTo("2020-11-11 08:00:00");
req.setUserIdList(Arrays.asList("manager"));
req.setOffset(0L);
req.setLimit(10L);
req.setIsI18n(true);
OapiAttendanceListResponse rsp = client.execute(req, access_token);
System.out.println(rsp.getBody());
```

Python

```
import dingtalk.api

req=dingtalk.api.OapiAttendanceListRequest("https://oapi.dingtalk.com/attendance/list")

req.workDateFrom="yyyy-MM-dd hh:mm:ss"
req.workDateTo="yyyy-MM-dd hh:mm:ss"
req.userIdList="1"
req.offset=0
req.limit=100
req.isI18n=true
try:
  resp= req.getResponse(access_token)
  print(resp)
except Exception,e:
  print(e)
```

PHP

```
include "TopSdk.php";
date_default_timezone_set('Asia/Shanghai');

$c = new DingTalkClient(DingTalkConstant::$CALL_TYPE_OAPI, DingTalkConstant::$METHOD_POST , DingTalkConstant::$FORMAT_JSON);
$req = new OapiAttendanceListRequest;
$req->setWorkDateFrom("yyyy-MM-dd hh:mm:ss");
$req->setWorkDateTo("yyyy-MM-dd hh:mm:ss");
$req->setUserIdList("1");
$req->setOffset("0");
$req->setLimit("100");
$req->setIsI18n("true");
$resp = $c->execute($req, $access_token, "https://oapi.dingtalk.com/attendance/list");
```

C#

```
IDingTalkClient client = new DefaultDingTalkClient("https://oapi.dingtalk.com/attendance/list");
OapiAttendanceListRequest req = new OapiAttendanceListRequest();
req.WorkDateFrom = "yyyy-MM-dd hh:mm:ss";
req.WorkDateTo = "yyyy-MM-dd hh:mm:ss";
req.UserIdList = "1";
req.Offset = 0L;
req.Limit = 100L;
req.IsI18n = true;
OapiAttendanceListResponse rsp = client.Execute(req, access_token);
Console.WriteLine(rsp.Body);
```

## **响应**

### **响应体**

| 名称 | 类型 | 示例值 | 描述 |
| --- | --- | --- | --- |
| recordresult | Recordresult[] |  | 打卡记录。 |
| sourceType | String | USER | 数据来源：   - **ATM**：考勤机打卡（指纹/人脸打卡） - **BEACON**：IBeacon - **DING\_ATM**：钉钉考勤机（考勤机蓝牙打卡） - **USER**：用户打卡 - **BOSS**：老板改签 - **APPROVE**：审批系统 - **SYSTEM**：考勤系统 - **AUTO\_CHECK**：自动打卡 |
| baseCheckTime | Date | 1599378660000 | 计算迟到和早退，基准时间。 |
| userCheckTime | Date | 1599378681000 | 实际打卡时间, 用户打卡时间的毫秒数。 |
| procInstId | String | 59f77xxxx434 | 关联的审批实例 ID，当该字段非空时，表示打卡记录与请假、加班等审批有关。  **[!NOTE]**  字段语义与用途：   - **单值字段**：每条打卡结果最多返回一个关联审批单，返回的是「该条考勤结果实际关联的审批」，**不是同一时间段内全部审批的列表**。 - **有值时用途**：它是 [OA 审批流程实例 ID](0499-obtains-the-details-of-a-single-approval-instance-pop.md)，可用于查询审批表单、审批状态、操作记录等。 - **为空时**：由卡点关联规则决定，不能据此认定审批未生效。 |
| approveId | Number | 2376620852 | 关联的审批 ID，当该字段非空时，表示打卡记录与请假、加班等审批有关。  **[!NOTE]**  字段语义与用途：   - **单值字段**：与`procInstId`一样是单值，每条打卡结果最多关联一个审批。 - **有值时用途**：用于标识考勤关联，不能代替流程实例 ID（procInstId），可用于[假勤审批](0164-attendance-overview.md)相关接口。 - 不要与「通知审批通过/撤销」中的外部自定义 `approve_id` 混用。 |
| locationResult | String | Normal | 位置结果：   - **Normal**：范围内 - **Outside**：范围外 - **NotSigned**：未打卡 |
| timeResult | String | Normal | 打卡结果：   - **Normal**：正常 - **Early**：早退 - **Late**：迟到 - **SeriousLate**：严重迟到 - **Absenteeism**：旷工迟到 - **NotSigned**：未打卡 |
| checkType | String | OnDuty | 考勤类型：   - **OnDuty**：上班 - **OffDuty**：下班 |
| userId | String | manager4220 | 打卡人的userId。 |
| workDate | Date | 1599321600000 | 工作日。 |
| recordId | Number | 43002777448 | 打卡记录ID。 |
| planId | Number | 145342017988 | 排班ID。 |
| groupId | Number | 685935028 | 考勤组ID。 |
| id | Number | 101135139831 | 唯一标识ID。 |
| timeZoneId | String | Asia/Shanghai | 打卡时区，默认“Asia/Shanghai”。  **[!NOTE]**   - 如需使用该参数，请使用HTTP的方式调用该接口（SDK不返回）。 - 需购买钉钉假勤旗舰版并开通多时区权益后返回，如何开通可参考[多时区考勤管理](https://alidocs.dingtalk.com/i/p/Y7kmbokZp3pgGLq2/docs/amweZ92PV6vZQrObivBOaaamVxEKBD6p?dontjump=true)。 |
| hasMore | Boolean | false | 分页返回参数，是否还有更多数据：   - **true**：有 - **false**：没有 |
| errmsg | String | ok | 返回码描述。 |
| errcode | Number | 0 | 返回码。 |

### **响应体示例**

```
{
  "errcode": 0,
  "recordresult": [
    {
      "checkType": "OnDuty",
      "locationResult": "Normal",
      "baseCheckTime": 1599372300000,
      "groupId": 685935028,
      "timeResult": "Normal",
      "userId": "manager4220",
      "recordId": 42833709096,
      "workDate": 1599321600000,
      "sourceType": "APPROVE",
      "userCheckTime": 1599372300000,
      "planId": 145583519353,
      "id": 100068640553,
      "timeZoneId":"Asia/Shanghai"
    },
    {
      "checkType": "OffDuty",   
      "locationResult": "Normal",
      "baseCheckTime": 1599373560000,
      "groupId": 685935028,
      "timeResult": "Normal",
      "userId": "manager4220",
      "recordId": 43003136655,
      "workDate": 1599321600000,
      "sourceType": "USER",
      "userCheckTime": 1599373608000,
      "planId": 144623724178,
      "id": 100375228689,
      "timeZoneId":"Asia/Shanghai"
    }
  ],
  "hasMore": false,
  "errmsg": "ok"
}
```

### **错误码**

若调用该接口报错，可根据错误信息在[全局错误码](0013-server-api-error-codes-1.md)文档中查找解决方案。
