---
title: "用户手动修改听记变更事件"
source_url: "https://open.dingtalk.com/document/development/events-minutes-content-changed"
namespace: "development"
slug: "events-minutes-content-changed"
group: "应用开发"
tab: "事件订阅"
breadcrumb: "音视频 > AI 听记 > 用户手动修改听记变更事件"
doc_id: "doc_e96ea214d36e40da"
updated_at: "2026-12-16 11:22:32"
---

> Source: https://open.dingtalk.com/document/development/events-minutes-content-changed
> Path: 应用开发 / 事件订阅 / 音视频 > AI 听记 > 用户手动修改听记变更事件
> Updated: 2026-12-16 11:22:32

# 用户手动修改听记变更事件

## 事件信息

| 名称 | 值 |
| --- | --- |
| 中文名称 | 用户手动修改听记变更事件 |
| 英文名称 | minutes\_content\_changed |

## 功能描述

钉钉 AI 听记的内容被修改时推送该事件，用于通知订阅方某条听记的哪一类内容发生了变更。变更类型包括标题、转写正文、摘要、章节、待办、笔记六类，由 subType 字段区分。

## 支持应用类型

| 应用类型 | Stream模式推送 | HTTP推送 | SyncHTTP/RDS推送 |
| --- | --- | --- | --- |
| 企业内部应用 | 支持 | 支持 | 不支持 |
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
- `data.eventId`（string）：事件唯一 ID，与信封层 eventId 一致，消费端用它做幂等去重（同一操作可能重复推送）
- `data.creatorUnionId`（string）：听记创建人的 unionId
- `data.subType`（string）：内容变更类型，枚举：title\_changed 标题变更、summary\_changed 智能摘要变更、text\_changed 原文段落变更、todo\_changed 待办变更、chapter\_changed 章节/关键要点变更、attachment\_changed 笔记（标记）变更
- `data.taskUuid`（string）：听记全局唯一标识，可直接用于调用听记开放 API 查询详情

### **事件体示例**

```
{
  "eventUnifiedAppId": "bbb381b6-f01xxxxx58daac",
  "eventCorpId": "ding9f50b15bxxxx16741",
  "eventType": "minutes_content_changed",
  "eventId": "c7c7120f2c07419**ebdba0318c8",
  "eventBornTime": 1683533823336,
  "data": {
    "eventId": "22dd08855c4dxxxxab959ce458447cc4",
    "creatorUnionId": "jjOT38tAxxxxxxxxxxxxxxxxxx",
    "subType": "title_changed",
    "taskUuid": "7632756964xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx5f35"
  }
}
```

HTTP推送

### root

- `EventType`（String）：事件英文名称。
- `EventTime`（Long）：事件发生的时间。
- `CorpId`（String）：企业corpId。
- `BizId`（String）：无业务意义，幂等。
- `eventId`（string）：事件唯一 ID，与信封层 eventId 一致，消费端用它做幂等去重（同一操作可能重复推送）
- `creatorUnionId`（string，必填）：听记创建人的 unionId
- `subType`（string，必填）：内容变更类型，枚举：title\_changed 标题变更、summary\_changed 智能摘要变更、text\_changed 原文段落变更、todo\_changed 待办变更、chapter\_changed 章节/关键要点变更、attachment\_changed 笔记（标记）变更
- `taskUuid`（string，必填）：听记全局唯一标识，可直接用于调用听记开放 API 查询详情

### **事件体示例**

```
{
  "EventType": "minutes_content_changed",
  "EventTime": 1663143335567,
  "CorpId": "ding9f50b15bxxxx16741",
  "BizId": "1663**35567",
  "eventId": "22dd08855c4dxxxxab959ce458447cc4",
  "creatorUnionId": "jjOT38tAxxxxxxxxxxxxxxxxxx",
  "subType": "title_changed",
  "taskUuid": "7632756964xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx5f35"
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
- `biz_data.eventId`（string）：事件唯一 ID，与信封层 eventId 一致，消费端用它做幂等去重（同一操作可能重复推送）
- `biz_data.creatorUnionId`（string）：听记创建人的 unionId
- `biz_data.subType`（string）：内容变更类型，枚举：title\_changed 标题变更、summary\_changed 智能摘要变更、text\_changed 原文段落变更、todo\_changed 待办变更、chapter\_changed 章节/关键要点变更、attachment\_changed 笔记（标记）变更
- `biz_data.taskUuid`（string）：听记全局唯一标识，可直接用于调用听记开放 API 查询详情

### **biz\_data数据示例(biz\_type=507)**

```
{
  "corp_id": "ding9f50b15bxxxx16741",
  "biz_id": "1663**35567",
  "biz_type": 507,
  "biz_data": {
    "eventId": "22dd08855c4dxxxxab959ce458447cc4",
    "syncAction": "minutes_content_changed",
    "creatorUnionId": "jjOT38tAxxxxxxxxxxxxxxxxxx",
    "subType": "title_changed",
    "taskUuid": "7632756964xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx5f35"
  }
}
```
