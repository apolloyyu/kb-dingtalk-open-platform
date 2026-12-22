---
title: "更新日志"
source_url: "https://open.dingtalk.com/document/development/event-log"
namespace: "development"
slug: "event-log"
group: "应用开发"
tab: "事件订阅"
breadcrumb: "更新日志"
doc_id: "ErYhfh3yI8"
updated_at: "2026-12-22 18:18:26"
---

> Source: https://open.dingtalk.com/document/development/event-log
> Path: 应用开发 / 事件订阅 / 更新日志
> Updated: 2026-12-22 18:18:26

# 更新日志

事件订阅相关的更新内容，包含事件新增、事件升级、事件目录调整、事件名称调整等内容。

## 2026-12

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| AI 听记 | **新增事件订阅：**   - [听记转写或纪要生成完成](0079-events-minutes-task-finished-isv.md)：本事件用于当听记的转写原文或AI纪要生成完成时，通知已订阅的第三方企业应用。 - [用户手动修改听记变更事件](0078-events-minutes-content-changed.md)：本事件用于当用户手动修改AI听记的标题、转写正文、摘要、章节、待办或笔记时，通知开发者具体内容变更类型。 | - 企业内部应用 - 第三方企业应用 |

## 2026-11

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 电子签 | **新增事件订阅：**   - [钉钉电子签流程状态变更](0107-events-ai-sign-flow-status-change.md)：本事件用于当签署流程或签署任务状态发生变更时，通知开发者状态变更事件。 | - 企业内部应用 - 第三方企业应用 |
| 视听智能服务 | **新增事件订阅：**   - [BV看鉴录制状态变更事件](0131-events-kanjian-recording-status-changed.md)：本事件用于当BV看鉴设备开始或结束录制时，通知开发者录制状态变更。 - [BV看鉴设备上下线事件](0129-events-kanjian-device-online-changed.md)：本事件用于当看鉴BV设备上线或离线时，通知订阅应用设备在线状态变化。 - [BV看鉴记录状态变更事件](0130-events-kanjian-record-status-changed.md)：本事件用于当BV看鉴录制记录的状态（如上传完成、分析完成、总结完成）发生变更时，通知订阅应用。 | - 企业内部应用 |
| DingTalk A1 | **新增事件订阅：**   - [A1行业版听记预创建事件](0125-events-aone-industry-minutes-precreated.md)：本事件用于当A1行业版录音文件上传并预分配听记UUID时，通知开发者该预创建事件。 - [A1企业听记预创建事件](0124-events-aone-minutes-precreated.md)：本事件用于当A1企业录音文件上传并预分配听记UUID时，通知开发者预创建事件。 | - 企业内部应用 - 第三方企业应用 |

## 2026-09

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 智能招聘 | **新增事件订阅：**  [AI招聘消息通知事件](0148-events-hire-agent-notification.md)本事件用于当AI招聘人才库激活状态发生变化时，通知开发者相关消息。 | - 企业内部应用 - 第三方企业应用 |

## **2026年08月**

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 智能招聘 | **新增事件订阅：**   - 新增[AI招聘找简历事件变更](0149-events-hire-agent-sourcing-task-change.md)，AI招聘找简历任务任务变更的相关数据推送。 | - 企业内部应用 - 第三方企业应用 |
| 视听智能服务 | **新增事件订阅：**   - 新增[DingTalkB1设备状态变更事件](0132-events-badge-device-status-change.md)，DingTalkB1设备状态发生变更事件。 | - 企业内部应用 - 第三方企业应用 |

## **2026年07月**

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| DingTalk A1 | **新增事件订阅：**   - 新增[DingTalkA1小助理状态变更](0126-events-aone-assistant-status-change-1.md)，DingTalkA1小助理状态变更事件。 - 新增[DingTalkA1小助理总结完成事件](0127-events-aone-assistant-summary-change.md)，DingTalkA1小助理执行分析结果事件。 | - 企业内部应用 - 第三方企业应用 |
| AIoT平台 | **新增事件订阅：**   - 新增[AIoT设备上行事件](0121-events-aiot-device-uplink-event.md)，设备上行事件，包括设备状态变更事件、物模型事件。 | - 企业内部应用 - 第三方企业应用 |
| 教育 | **新增事件订阅：**   - 新增[打卡任务更新](0235-events-edu-card-update.md)，对已创建且未结束、未删除的打卡任务进行信息更新时，触发此事件的推送。 - 新增[打卡任务结束](0236-events-edu-card-end.md)，当打卡任务被提前结束时，触发此事件的推送。 - 新增[打卡任务删除](0237-events-edu-card-delete.md)，当已创建且未结束的打卡任务被删除时，触发此事件的推送。 | - 企业内部应用 - 第三方企业应用 |
| 视听智能服务 | **新增事件订阅：**   - 新增[智能工牌自定义AI分析项完成事件](0134-events-dvi-custom-ai-analysis-completed.md)，智能工牌应用中客户自定义的AI分析项分析完成的通知事件。 | - 企业内部应用 - 第三方企业应用 |

## **2026年06月**

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 视听智能服务 | **新增事件订阅：**   - 新增[AI销售管理设备使用人变更事件](0133-events-dvi-device-owner-change.md)，AI销售管理中的设备使用人发生变更时产生的事件。 | - 企业内部应用 - 第三方企业应用 |

## **2026年05月**

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 文档 | **新增事件订阅：**   - 新增[文档导出任务完成事件](0013-events-doc-export-completed.md)，当文档导出任务状态发生变更（如成功、失败等）时，钉钉推送发生变更的文档导出任务信息，以便获得文档导出任务结果。 | - 企业内部应用 - 第三方企业应用 |

## **2026年04月**

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 专属开放 | **新增事件订阅：**   - 新增[专属可信设备删除推送事件](0219-events-exclusive-delete-trusted-device.md)，删除专属可信设备时触发该事件。 | - 企业内部应用 - 第三方企业应用 |

## **2026年03月**

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 组织大脑 | **新增事件订阅：**   - 新增[组织大脑人才池新增](0191-events-hrbrain-talent-pool-add.md)，人才池创建的事件，当组织大脑人才池新增时，会通知订阅方。 - 新增[组织大脑人才池编辑](0192-events-hrbrain-talent-pool-edit.md)，人才池编辑的事件，当组织大脑人才池修改时，会通知订阅方。 - 新增[组织大脑人才池删除](0193-events-hrbrain-talent-pool-delete.md)，人才池删除的事件，当组织大脑人才池删除时，会通知订阅方。 - 新增[组织大脑人才池人员新增](0194-events-hrbrain-talent-pool-staff-add.md)，人才池人员增加的事件，当人才池人员入池，会通知订阅方。 - 新增[组织大脑人才池人员删除](0195-events-hrbrain-talent-pool-staff-delete.md)，人才池人员删除的事件，当人才池人员出池，会通知订阅方。 | - 企业内部应用 - 第三方企业应用 |

## **2025年12月**

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 应用市场 | **新增事件订阅：**   - 新增[市场AI助理下单](0206-events-market-ai-agent-order.md)，当企业在钉钉市场购买开通AI助理产生订单时刻，推送的订单信息事件内容。 | - 企业内部应用 - 第三方企业应用 |

## **2025年11月**

| **类目** | **说明** | **应用范围** |
| --- | --- | --- |
| 音视频 | **新增事件订阅：**   - 新增[设备中控事件](0081-events-open-meeting-room-central-control.md)，当使用设备中控功能时，钉钉推送的设备状态变化事件。 | - 企业内部应用 - 第三方企业应用 |
| Agoal | **新增事件订阅：**   - 新增[Agoal新增指标事件](0178-events-agoal-indicator-add.md)，当Agoal管理员在Agoal中新增指标时，会发送事件通知订阅方新增指标的信息。 - 新增[Agoal修改指标事件](0179-events-agoal-indicator-modify.md)，当Agoal管理员在Agoal中修改指标内容时，会发送事件通知订阅方被修改指标的信息。 - 新增[Agoal复制指标事件](0180-events-agoal-indicator-copy.md)，当Agoal管理员在Agoal中复制指标时，会发送事件通知订阅方被复制指标及复制生成的指标信息。 - 新增[Agoal删除指标事件](0181-events-agoal-indicator-remove.md)，当Agoal管理员在Agoal中删除指标时，会发送事件通知订阅方被删除指标的信息。 | - 企业内部应用 - 第三方企业应用 |
