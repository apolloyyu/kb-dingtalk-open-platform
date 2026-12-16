---
title: "听记转写或纪要生成完成"
source_url: "https://open.dingtalk.com/document/development/events-minutes-task-finished-isv"
namespace: "development"
slug: "events-minutes-task-finished-isv"
group: "应用开发"
tab: "事件订阅"
breadcrumb: "音视频 > AI 听记 > 听记转写或纪要生成完成"
doc_id: "doc_07deba44568e4b9d"
updated_at: "2026-12-16 09:57:21"
---

> Source: https://open.dingtalk.com/document/development/events-minutes-task-finished-isv
> Path: 应用开发 / 事件订阅 / 音视频 > AI 听记 > 听记转写或纪要生成完成
> Updated: 2026-12-16 09:57:21

# 听记转写或纪要生成完成

## 事件信息

| 名称 | 值 |
| --- | --- |
| 中文名称 | 听记转写或纪要生成完成 |
| 英文名称 | minutes\_task\_finished\_isv |

## 功能描述

每当一篇听记的转写原文或 AI 纪要生成完成，向该听记所属企业中已获授权并订阅的第三方企业应用发送对应的完成通知。taskUuid 标识听记，minutesEventType 区分原文和纪要。

## 支持应用类型

| 应用类型 | Stream模式推送 | HTTP推送 | SyncHTTP/RDS推送 |
| --- | --- | --- | --- |
| 第三方企业应用 | 支持 | 不支持 | 支持 |

## 事件体描述

Stream模式推送

### 字段说明

- `eventUnifiedAppId`（String，必填）：统一应用身份Id。
- `eventCorpId`（String）：事件所属的corpId。
- `eventType`（String）：事件类型。
- `eventId`（String）：事件的唯一Id。
- `eventBornTime`（Long）：事件生成时间。
- `data`（object）：事件体data。
- `data.taskUuid`（string）：听记唯一标识，可用于查询已生成的产物。
- `data.minutesEventType`（string）：text\_generated 表示转写原文已生成，summary\_generated 表示 AI 纪要已生成。
- `data.bizType`（integer）：听记的业务类型，例如 2 表示上传文件转听记。
- `data.userId`（string）：听记创建人在听记所属企业的用户 ID（userId，又称 staffId）。无法取得时省略。

### **事件体示例**

```
{
  "eventUnifiedAppId": "bbb381b6-f01xxxxx58daac",
  "eventCorpId": "ding9f50b15bxxxx16741",
  "eventType": "minutes_task_finished_isv",
  "eventId": "c7c7120f2c07419**ebdba0318c8",
  "eventBornTime": 1683533823336,
  "data": {
    "bizType": 2,
    "minutesEventType": "text_generated",
    "userId": "staff_001",
    "taskUuid": "76327569xxxxxxx3633305f35"
  }
}
```

SyncHTTP/RDS推送

为RDS推送方式时，数据插入表open\_sync\_biz\_data\_medium中。

### root

- `corp_id`（String）：企业corp\_id。
- `biz_id`（String）：biz\_id无业务意义，幂等。
- `biz_type`（Integer）：事件bizType。
- `biz_data`（object）：事件bizData介绍。
- `biz_data.syncAction`（String）：事件英文名。
- `biz_data.eventId`（String）：事件的唯一Id。
- `biz_data.taskUuid`（string）：听记唯一标识，可用于查询已生成的产物。
- `biz_data.minutesEventType`（string）：text\_generated 表示转写原文已生成，summary\_generated 表示 AI 纪要已生成。
- `biz_data.bizType`（integer）：听记的业务类型，例如 2 表示上传文件转听记。
- `biz_data.userId`（string）：听记创建人在听记所属企业的用户 ID（userId，又称 staffId）。无法取得时省略。

### **biz\_data数据示例(biz\_type=520)**

```
{
  "corp_id": "ding9f50b15bxxxx16741",
  "biz_id": "1663**35567",
  "biz_type": 520,
  "biz_data": {
    "eventId": "c7c7120f2c07419**ebdba0318c8",
    "bizType": 2,
    "minutesEventType": "text_generated",
    "syncAction": "minutes_task_finished_isv",
    "userId": "staff_001",
    "taskUuid": "76327569xxxxxxx3633305f35"
  }
}
```
