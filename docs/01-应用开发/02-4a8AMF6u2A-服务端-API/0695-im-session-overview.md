---
title: "概述"
source_url: "https://open.dingtalk.com/document/development/im-session-overview"
namespace: "development"
slug: "im-session-overview"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "即时通信 > 概述"
doc_id: "8s8KVFzInb"
updated_at: "2026-12-22 11:23:48"
---

> Source: https://open.dingtalk.com/document/development/im-session-overview
> Path: 应用开发 / 服务端 API / 即时通信 > 概述
> Updated: 2026-12-22 11:23:48

# 概述

## **机器人**

### **概念**

机器人作为一种独立的应用能力，在钉钉中扮演着重要角色。只需进行简单的设置，机器人就能够在单聊场景或群聊场景中发送消息通知，或者提供与用户的交互式服务。利用机器人，可以有效地将业务信息和任务融入钉钉的聊天环境中，从而加速工作流程和团队协作。

![机器人能力 ](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/6217523761/p548652.gif)

### **机器人类型**

| **类型** | **是否支持群聊** | **是否支持单聊** | **创建方式** |
| --- | --- | --- | --- |
| 企业机器人 | ✅（内部群） | ✅ | [配置企业机器人](../01-XOnnmGCTbn-开发指南/0078-configure-the-robot-application.md) |
| 第三方企业应用-机器人 | ✅（内部群） | ✅ | [第三方企业机器人](../01-XOnnmGCTbn-开发指南/0082-third-party-enterprise-robots.md) |
| 自定义机器人 | ✅（外部群&&内部群） | ❌ | [创建自定义机器人](../01-XOnnmGCTbn-开发指南/0083-custom-bot-creation-and-installation.md) |
| 群模板机器人 | ✅（内部群） | ❌ | [创建群模板机器人](../01-XOnnmGCTbn-开发指南/0094-creation-and-installation-of-swarm-template-robots.md) |

更多信息可参看[开发机器人应用-概述](../01-XOnnmGCTbn-开发指南/0077-robot-application-overview.md)。

### **机器人 ID**

| **机器人类型** | **唯一标识字段** | **查看路径** |
| --- | --- | --- |
| 企业内部/第三方应用机器人 | robotCode | image.png |
| 群模板机器人 | ID | image.png |
| 自定义机器人 | 暂无 | 暂无 |

## **会话管理**

### **概念**

会话管理是钉钉通过开放多样的方式根据业务的需要创建、设置和管理群以及群内的成员，还可以为用户提供基于具体业务场景下的群内服务，将沟通和协同融合起来，让组织成员在群聊中通过丰富的群能力实现高效的、结构化的、明确的协作和沟通，提高协同办公效率。

![会话管理能力 ](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/5486523761/p548650.gif)

### **版本说明**

钉钉会话管理分为「群管理」和「场景群」两代版本，两个版本均可以实现群聊会话的基本管理功能，但是场景群对群聊会话在组织协同方面做了更多功能扩充：

| **功能说明** | **群管理** | **场景群** |
| --- | --- | --- |
| 群聊会话及成员的基本管理 | ✅ | ✅ |
| 实现群聊会话中高级功能的预置（如群吊顶、群快捷入口、群机器人等） | ❌ | ✅ |
| 根据群模板实现API批量管理群聊会话的功能 | ❌ | ✅ |
| 根据群模板自定义组织内的群类型及其功能 | ❌ | ✅ |

## **消息通知**

### **概念**

企业工作通知会话中某个微应用的名义推送到员工的通知消息，例如生日祝福、入职提醒等。

![工作通知 ](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/1419906361/p348265.png)

### **使用模板发送工作通知**

消息模板是第三方企业应用通过工作通知推送消息的升级，在提供更加简化和规范体验的消息模板开发配置能力的同时，也能对客户侧提供更加安全和可管可控的消息通知能力。

> **[!NOTE]**
>
> - 消息模板只支持第三方企业应用，不支持企业内部应用。
> - 只有审核通过的消息模板，可用来推送工作通知消息。

![模版类型](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/6441106361/p347761.png)

- **Markdown**模板

  Markdown模板使用Markdown语法配置和发送消息，适用于非操作的纯通知消息类型。通过Markdown模板，可以方便地支持文本、图片、链接等展现方式。
- **ActionCard**模板

  ActionCard模板是以ActionCard消息类型来发送消息的，支持消息内容和行动点操作组合类消息，适用于在消息中需要通过单个或多个行动点快速处理的场景。

  ActionCard模板在Markdown模板的基础上，支持整体跳转和独立跳转的样式。
- **Form**模板

  Form模板基于OA消息类型来发送消息。适用于订单等消息展示，支持跳转查看消息详情。

如下图所示，使用消息模板发送工作通知需要完成以下操作：

1. 创建并配置消息模板，详情请参考[消息模板](0763-manage-message-templates.md)。
2. 模板审核。
3. 调用使用模板发送工作通知接口，详情请参考[使用模板发送工作通知消息](0769-work-notification-templating-send-notification-interface.md)。

![模板使用流程](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/0520525061/p178871.png)

## **互动卡片**

### **概念**

钉钉互动卡片是一种即时交互、多人协同、数据驱动的轻量卡片，它能够将原本复杂的应用解构成一个个轻量级的卡片在钉钉的各个场域（场域的解释请参考下文名词解释部分）上运行。用户可以在卡片上完成互动协同，提高用户的沟通效率，同时帮助业务更好地触达用户。

### **卡片特性**

- **数据驱动**

  钉钉的互动卡片由模板和数据组成，数据决定了卡片的内容。在正常情况下，开发者只需要搭建一次卡片模板，后续只需要通过数据来驱动不同的卡片样式和内容即可。

  ![互动卡片介绍](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p548957.png)

  卡片的数据还具备另外一个特点，即卡片数据具备动态性。普通的文本消息一旦发送出去，内容就无法变更，而互动卡片凭借灵活的数据驱动能力，能够让开发者自由地更新卡片上的数据，让卡片内容“动”起来。

  ![ezgif](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/3536989661/p520572.gif)
- **即时交互、多人协同**

  传统的消息都是静态的，更多的是作为内容的载体。而互动卡片除了可以展示丰富的内容之外，还支持让用户在卡片上进行轻量级的交互，交互的结果实时在卡片上同步显示。这意味着卡片不仅作为内容的载体，还是一个可操作可互动的轻量级应用，用户从此不再需要打开额外的页面去完成操作，直接在钉钉聊天窗口即可完成所有操作。

  ![ezgif](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/3536989661/p521274.gif)

  同时互动卡片还具备多人协同的能力，同一个卡片状态变更会实时同步，如下方的审批卡片，当审批员在互动卡片上完成审批的操作之后，发起审批的用户在卡片上即可看到最新的审批通过状态。

  ![ezgif-2-ce0aac35aa](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/3536989661/p522208.gif)
- **多场域运行**

  钉钉互动卡片最常见于聊天窗口中，通常以卡片消息的方式与大家见面。但其实互动卡片不仅仅可以在聊天中运行，它还可以运行在其他场景。

  如下图，消息互动卡片和群吊顶互动卡片均是由同一个互动卡片模板所创建的。吊顶上的互动卡片拥有消息互动卡片消息的所有能力，但吊顶上的互动卡片尺寸是固定的。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p522406.png)

### **卡片类型**

钉钉互动卡片的类型包括：消息卡片、标准卡片、吊顶卡片、通讯录卡片以及工作台卡片等，是在创建卡片模板时所确定的，不同的类型的卡片适用于不同的业务场景，卡片的能力和样式也有所差异。

- **消息卡片**

  消息卡片是钉钉互动卡片最常见的类型，其以聊天消息的形式出现在群聊或者单聊中，提供多端一致的信息展示与协同交互能力，拥有最丰富的组件和能力。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/5382992761/p526933.png)
- **标准卡片**

  标准卡片是钉钉通用的卡片类型，会针对不同的投放场景进行能力与样式的自适应，确保同一个卡片模板在聊天消息、群聊吊顶、协作、工作台等场景中拥有一致的使用体验，但是相对消息卡片来说组件较少、样式较少。如果开发者有跨场景同时投放互动卡片需求，则需要使用标准卡片模板进行卡片搭建。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/5382992761/p526931.png)
- **吊顶卡片**

  吊顶卡片以置顶消息的形式出现在群聊中，它拥有互动卡片的所有能力，但尺寸是固定的，可以用于承载数据看板、公告通知类的信息。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/5382992761/p526934.png)
- **通讯录卡片**

  通讯录卡片可以由组织管理员配置，作为插件的形式插入到企业员工个人的 Profile 中，为员工提供便捷的数据展示或访问入口。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p536208.png)
- **工作台卡片**

  工作台卡片是一种特殊的卡片类型，专用于工作台插件的开发，开发者可以使用工作台卡片快速搭建并发布工作台插件。更多内容请参考[自建工作台卡片的创建和使用](../../08-工作台/02-Qzb8Lpee2t-使用教程/0006-add-self-built-interactive-cards-to-the-workbench.md)。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/5382992761/p526935.png)

### **应用场景**

钉钉互动卡片由于其丰富的样式能力以及交互能力，能够实现非常强大的功能。以下是部分典型的应用场景：

![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p522340.png)

![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p522341.png)

![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p522342.png)

![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p522343.png)

![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p522344.png)

![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/2531993871/p522345.png)

## **开放概览**

### **开放接口列表**

#### **机器人**

机器人提供了丰富的接口开放能力，开发者通过API接口可以实现机器人发送和接收消息的操作。

- **DING消息**

  | **API** | **API说明** | **适用类型** | **API版本** |
  | --- | --- | --- | --- |
  | [发送DING消息](0709-robot-sends-nail-message.md) | 使用企业内机器人发送DING消息，可发送应用内DING、短信DING、电话DING。 | 企业内部应用机器人 | 新版 |
  | [撤回已经发送的DING消息](0710-robot-withdraws-pin-message.md) | 调用本接口，可撤回使用企业机器人发送的DING消息。 | 企业内部应用机器人 | 新版 |
- **普通消息**

  | **API** | API说明 | **适用类型** | **API版本** |
  | --- | --- | --- | --- |
  | [批量发送人与机器人会话中机器人消息](0711-chatbots-send-one-on-one-chat-messages-in-batches.md) | 批量发送人与机器人会话（人与机器人单聊）中机器人消息。 | 第三方企业应用机器人 | 新版 |
  | [人与人会话中机器人发送普通消息](0712-the-robot-sends-ordinary-messages-in-a-person-to-person-conversation.md) | 人与人会话中机器人发送普通消息。 | 第三方企业应用机器人 | 新版 |
  | [机器人发送群聊消息](0713-the-robot-sends-a-group-message.md) | 应用机器人发送群聊消息。 | 企业内部应用机器人 | 新版 |
  | [自定义机器人发送群消息](0714-custom-robots-send-group-messages.md) | 使用自定义机器人发送群消息。 | 自定义机器人 | 新版 |
- **消息接收**

  | **API** | API说明 | **适用类型** | **API版本** |
  | --- | --- | --- | --- |
  | [下载机器人接收消息的文件内容](0716-download-the-file-content-of-the-robot-receiving-message.md) | 下载机器人接收消息的文件内容。 | 第三方企业应用机器人 | 新版 |
- **消息查询**

  | **API** | API说明 | **适用类型** | **API版本** |
  | --- | --- | --- | --- |
  | [批量查询人与机器人会话机器人消息是否已读](0717-chatbot-batch-query-the-read-status-of-messages.md) | 批量查询人与机器人会话时，机器人消息是否已读。 | 第三方企业应用机器人 | 新版 |
  | [查询人与人会话中机器人消息已读列表](0718-query-the-read-list-of-robot-messages-in-person-to-person-conversations.md) | 查询人与人会话中机器人消息已读列表。 | 第三方企业应用机器人 | 新版 |
  | [查询企业机器人群聊消息用户已读状态](0719-chatbot-queries-the-read-status-of-a-message.md) | 查询企业机器人群聊消息用户已读状态。 | 第三方企业应用机器人 | 新版 |
- **消息撤回**

  | **API** | API说明 | **适用类型** | **API版本** |
  | --- | --- | --- | --- |
  | [批量撤回人与机器人会话中机器人消息](0720-batch-message-recall-chat.md) | 批量撤回人与机器人会话中机器人消息。 | 第三方企业应用机器人 | 新版 |
  | [批量撤回人与人会话中机器人消息](0721-batch-withdrawal-of-single-chat-robot-messages-in-person-to-person-conversations.md) | 批量撤回人与人会话中机器人消息。 | 第三方企业应用机器人 | 新版 |
  | [企业机器人撤回内部群消息](0722-enterprise-chatbot-withdraws-internal-group-messages.md) | 企业机器人撤回内部群消息。 | 企业内部应用机器人 | 新版 |
- **机器人管理**

  | **API** | API说明 | **适用类型** | **API版本** |
  | --- | --- | --- | --- |
  | [获取群内机器人列表](0723-obtain-the-list-of-robots-in-the-group.md) | 获取群内机器人列表。 | 企业内部应用机器人 | 新版 |
- **快捷入口管理**

  | **API** | API说明 | **适用类型** | **API版本** |
  | --- | --- | --- | --- |
  | [设置单聊机器人快捷入口](0724-set-robot-quick-entrance.md) | 设置单聊机器人的快捷入口。 | 企业内部应用机器人 | 新版 |
  | [查询单聊机器人的快捷入口](0725-quick-entrance-of-inquiry-single-chat-robot.md) | 查询单聊机器人的快捷入口。 | 企业内部应用机器人 | 新版 |
  | [清空单聊机器人快捷入口](0726-clear-single-chat-robot-quick-entry.md) | 清空单聊机器人快捷入口。 | 企业内部应用机器人 | 新版 |

#### **会话管理**

会话管理提供了丰富的接口开放能力，开发者通过API接口可以实现群和企业业务系统打通。

- **群管理**

  | **API** | **API说明** | **API版本** |
  | --- | --- | --- |
  | [创建群会话](0735-create-common-group-new-version-v2.md) | 创建内部群跟普通群会话。 | 新版 |
  | [更新群会话](0736-api-updategroup.md) | 通过群chatid更新指定群会话的基本信息及成员。 | 新版 |
  | [查询群信息](0737-obtain-a-group-session.md) | 获取群设置和成员信息。 | 旧版 |
  | [更新群成员的群昵称](0738-set-a-group-nickname.md) | 更新群成员在群中的昵称。 | 旧版 |
  | [批量设置企业群管理员](0739-batch-setup-group-administrator.md) | 批量设置企业群内用户为管理员身份或批量取消企业群内用户的管理员身份。 | 新版 |
  | [设置禁止群成员私聊](0740-set-private-chat.md) | 设置群成员之间是否可以添加好友和私聊。 | 旧版 |
  | [获取入群二维码链接](0741-obtain-a-qr-code-link.md) | 获取群入群二维码邀请链接。 | 旧版 |
  | [获取群会话的OpenConversationId](0742-obtain-group-openconversationid.md) | 通过chatId查询OpenConversationId。 | 新版 |
- **场景群**

  - **群管理**

    | **API** | **API说明** | **API版本** |
    | --- | --- | --- |
    | [创建场景群](0743-create-a-scene-group.md) | 根据群模板ID创建群。 | 新版 |
    | [更新场景群](0744-api-updatescenegroup.md) | 根据群ID更新群信息。 | 新版 |
    | [添加场景群成员](0746-api-addscenegroupmember.md) | 向群内新增群成员（群成员人数上限1000）。 | 新版 |
    | [删除场景群成员](0747-api-removescenegroupmember.md) | 根据群ID和群成员ID删除群成员。 | 新版 |
    | [查询场景群基本信息](0752-queries-the-basic-information-of-a-scenario-group.md) | 根据群ID获取群名称、群图标、群主id、入群链接、群设置项等信息。 | 旧版 |
    | [设置场景群成员禁言状态](0753-set-group-members-access-control.md) | 设置场景群内的群成员禁言状态。 | 新版 |
    | [查询场景群禁言状态](0750-query-group-silence-status.md) | 查询群和群内成员的禁言状态。 | 新版 |
    | [更新场景群成员的群昵称](0754-update-group-nicknames.md) | 根据群ID和群成员ID，更新群成员的群昵称。 | 新版 |
    | [更新场景群管理员](0749-update-group-administrators.md) | 更新群的群管理员。 | 新版 |
    | [查询场景群简要信息](0751-query-group-information.md) | 根据群ID查询群名称、群图标、群主id等基本信息。 | 新版 |
    | [查询场景群成员](0748-query-group-members.md) | 查询群成员信息。 | 新版 |
    | [解散场景群](0745-api-dsbandopenscenegroup.md) | 根据群ID解散指定群。 | 新版 |
    | [查询场景群内群模板机器人](0755-search-group-scene-template-robot.md) | 查询群内群模板机器人信息。 | 新版 |
  - **群模板**

    | **API** | **API说明** | **API版本** |
    | --- | --- | --- |
    | [启用群模板](0756-enable-a-group-template.md) | 根据群模板ID启用群模板。 | 旧版 |
    | [停用群模板](0757-disable-a-group-template.md) | 根据群模板ID停用群模板。 | 旧版 |
  - **群吊顶**

    | **API** | **API说明** | **API版本** |
    | --- | --- | --- |
    | [创建并开启互动卡片吊顶](0758-send-group-helper-message.md) | 创建并开启会话中的互动卡片吊顶。 | 新版 |
    | [关闭互动卡片吊顶](0759-close-interactive-card-ceiling.md) | 关闭会话中的互动卡片吊顶。 | 新版 |
  - **群助手**

    | **API** | **API说明** | **API版本** |
    | --- | --- | --- |
    | [发送群助手消息](0760-group-template-robot-message.md) | 通过群模板定义的机器人向群内发送消息。 | 旧版 |

#### **消息通知**

消息通知提供了丰富的接口开放能力，开发者通过API接口可以实现消息通知和企业业务系统打通。

| **API** | **API说明** | **API版本** |
| --- | --- | --- |
| [发送工作通知](0766-asynchronous-sending-of-enterprise-session-messages.md) | 发送工作通知消息。 | 旧版 |
| [更新工作通知状态栏](0768-update-work-notification-status-bar.md) | 更新OA工作通知消息的状态。 | 旧版 |
| [获取工作通知消息的发送进度](0770-obtain-the-sending-progress-of-asynchronous-sending-of-enterprise-session.md) | 获取工作通知消息的发送进度。 | 旧版 |
| [获取工作通知消息的发送结果](0771-gets-the-result-of-sending-messages-asynchronously-to-the-enterprise.md) | 查询工作通知消息的发送结果。 | 旧版 |
| [撤回工作通知消息](0767-notification-of-work-withdrawal.md) | 撤回工作消息通知。 | 旧版 |
| [使用模板发送工作通知消息](0769-work-notification-templating-send-notification-interface.md) | 使用消息模板发送工作通知。 | 旧版 |

#### **互动卡片**

- **基础卡片**

  | **API** | **API说明** | **API版本** |
  | --- | --- | --- |
  | [创建卡片](0774-interface-for-creating-a-card-instance.md) | 调用本接口创建卡片实例，可以设置卡片的基本数据、设置动态数据源、卡片所在场域等内容。 | 新版 |
  | [投放卡片](0775-delivery-card-interface.md) | 调用本接口实现多个指定场域的卡片投放。 | 新版 |
  | [更新卡片](0776-interactive-card-update-interface.md) | 调用本接口实现更新卡片。 | 新版 |
  | [创建并投放卡片](0778-create-and-deliver-cards.md) | 调用本接口，可以创建卡片实例，并将卡片投放至多个指定场域。 | 新版 |
  | [关闭吊顶卡片](0777-api-closetopcard.md) | 调用本接口可关闭通过卡片投放接口投放的吊顶卡片。 | 新版 |
  | [AI卡片流式更新](0779-api-streamingupdate.md) | 通过本接口持续更新的内容，在客户端会呈现一种打字机效果。 | 新版 |
  | [注册卡片回调地址](0780-register-card-callback-address.md) | 调用本接口注册卡片回调地址。 | 新版 |
  | [新增或者更新卡片的场域信息](0782-add-field-interface.md) | 调用本接口新增或者更新卡片实例的场域信息。 | 新版 |
  | [卡片平台模板复制](0781-api-copytemplate.md) | 调用本接口，根据模板ID复制模板。 | 新版 |
- **AI 卡片**

  | **API** | **API说明** | **API版本** |
  | --- | --- | --- |
  | [更新 AI 卡片](0772-api-updateaicard.md) | 调用本接口，更新AI卡片。 | 新版 |
  | [创建并投放 AI 卡片](0773-api-createanddeliveraicard.md) | 调用本接口，创建并且投递AI卡片。 | 新版 |

### **回调事件列表**

#### **机器人**

机器人支持消息撤回和消息已读的回调事件：

- [机器人消息撤回事件](../04-LFcRvVD08N-事件订阅/0115-bot-message-withdrawal-event.md)
- [机器人消息已读事件](../04-LFcRvVD08N-事件订阅/0116-bot-message-read-event.md)

#### **会话管理**

会话管理支持群会话解散、群会话添加人员、删除人员、更换群主等等回调事件，更多事件可参考[事件订阅总览](../04-LFcRvVD08N-事件订阅/0002-org-event-overview.md)。

## **使用教程**

#### **机器人**

- **企业机器人**

  - 如需创建一个企业机器人，可参考[配置企业机器人](../01-XOnnmGCTbn-开发指南/0078-configure-the-robot-application.md)介绍。
  - 钉钉提供了[企业机器人发送群聊消息](0696-the-application-robot-in-the-enterprise-sends-group-chat-messages.md)和[企业机器人发送单聊消息](0697-the-application-robot-in-the-enterprise-sends-a-single-chat.md)的相关教程及示例代码，可点击链接查看相关介绍。
- **第三方企业机器人**

  - 如需创建一个第三方企业机器人，可参考[第三方企业机器人](../01-XOnnmGCTbn-开发指南/0082-third-party-enterprise-robots.md)介绍。
- **自定义机器人**

  - 如需创建一个自定义机器人，可参考[创建自定义机器人](../01-XOnnmGCTbn-开发指南/0083-custom-bot-creation-and-installation.md)介绍。
  - 钉钉提供了该机器人发送群聊消息的相关教程及示例代码，可查看[自定义机器人发送群聊消息](0698-custom-bot-to-send-group-chat-messages.md)文档中介绍。
- **群模板机器人**

  - 如需创建群聊会话时，同时将机器人添加至群内，可参考[创建群模板机器人](../01-XOnnmGCTbn-开发指南/0094-creation-and-installation-of-swarm-template-robots.md)介绍。

    > **[!IMPORTANT]**
    >
    > 群模板机器人只支持在场景群内发送群聊消息，不支持发送单聊消息。
  - 钉钉提供了该机器人发送群聊消息的相关教程及示例代码，可查看[群模板机器人发送群聊消息](0699-group-template-robot-sends-group-chat-message.md)文档中介绍。
- **三方工具机器人**

  - 如需发送消息能力，仅限于从 GitLab、GitHub、JIRA、阿里云 Codeup 和 Travis 推送消息到钉钉群内，可参考[Webhook 机器人](../01-XOnnmGCTbn-开发指南/0100-webhook-robot.md)介绍。

#### **会话管理**

钉钉提供了会话管理接口接入流程示例。

- [创建群聊会话（场景群）](0700-create-a-group-chat-session.md)
- [创建快捷入口（群插件）](0701-create-a-group-plug-in.md)
- [实现置顶卡片纯拉模式](0702-pure-pull-mode-process-guide.md)

#### **消息通知**

钉钉提供了消息通知接口接入流程示例。

- [点击工作通知跳转到钉钉小程序](0704-send-personal-work-notifications.md)
- [点击工作通知跳转到网页应用](0703-redirect-micro-applications-to-work-messages.md)

#### **互动卡片**

我们以视频的形式，系统性地讲解了互动卡片的基本使用方法，包含如何创建卡片模板、如何使用卡片变量，如何投放与更新卡片。同时，我们基于一个实际的业务诉求，介绍了卡片模板的一些实用搭建技巧，以及如何通过绑定卡片事件来实现卡片的互动。

[](https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20240724/nbbavo/%E3%80%90%E5%8D%A1%E7%89%87%E5%9F%BA%E7%A1%80%E8%83%BD%E5%8A%9B%E6%95%99%E7%A8%8B%E3%80%91%EF%BC%88%E5%85%A8%EF%BC%89.mov)

## 集成方案

#### **会话管理**

企业若需要集成更多场景群或群会话相关能力，可参考下方内容进行接入：

- [场景群机器人消息推送：群助手自动化通知与业务提醒](0706-group-assistant-sends-a-message.md)
- [群会话全生命周期管理：建群、查群、管群全链路实践](0707-group-session-operation-process.md)

#### **消息通知**

企业若需要集成更多消息通知相关能力，可参考下方内容进行接入：

- [工作通知消息管理：发送、查询与撤回开发实践](0705-work-notice-option.md)

## **名词解释**

- **会话**

  钉钉开放的会话类型主要包括**人与人单聊会话**、**群聊会话**2种。
- **群成员**

  指群聊会话中所有的组成成员。
- **群管理身份**

  指群聊会话中具备不同群管理权限的身份类型，包括**群主、群管理员、群普通成员**，它们具备的群管理权限范围为群主>群管理员>群普通成员。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/8289097971/p547987.png)
- **群角色**

  指群成员在群中被群主或群管理员赋予的角色，例如「产品经理」、「HR」等。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/8289097971/p547988.png)
- **群模板**

  通过预设群模板，并使用群模板创建群聊会话、或将普通内部群转为套用群模板的群，你可以将集群设置项、群内机器人、群内快捷入口等于一身的多样功能一次性安装到群内，你还可以通过群模板实现对群聊会话的批量化管理；同时，群模板支持设置可见范围并在+号建群入口中展示，让组织内用户直接在钉钉端内一键创建自定义类型的群聊会话。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/4925092761/p543335.png)
- **吊顶**

  群聊会话支持通过API将指定的内容填入指定群的吊顶中，展示通知、公告等信息，提高信息触达。
- **快捷入口**

  原群插件。通过群内的快捷栏快速打开常用的应用，无需跳转到工作台或应用广场，在群内实现业务高效流转

  群聊会话支持通过群模板和酷应用自定义指定群的快捷入口，包括具体的入口链接、顺序等；单聊机器人会话中的快捷入口也可通过API根据组织维度进行设定。

  如何创建快捷入口，可参考[创建快捷入口（群插件）](0701-create-a-group-plug-in.md)。
- **互动卡片**

  互动卡片在会话中是动态消息的一种类型，具有动态性、可交互性、多端统一等特点，能够更丰富的去展示信息，并且促进用户即刻沟通互动。
- **chatId**

  chatId用于唯一标识**群聊会话**，通过[创建群](1627-session-management-creates-groups.md)接口返回值获取。

  > **[!IMPORTANT]**
  >
  > 后续版本中**chatid**将不再使用，请将**openConversationId**作为群会话唯一标识。
- **openConversationId**

  openConversationId用于唯一识别**群聊会话**，通过[创建群](1633-create-a-scene-group-v2.md)接口返回值获取。
- **templateId**

  群模板的唯一识别ID，[开发者后台-开放能力-场景群-群模板](https://open-dev.dingtalk.com/fe/im#/group/list)的详情页面中可获取。![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/4925092761/p543332.png)
- **task\_id**

  task\_id是工作通知消息的唯一标识字段，调用[发送工作通知](0766-asynchronous-sending-of-enterprise-session-messages.md)接口返回该字段。

  可通过task\_id调用[获取工作通知消息的发送进度](0770-obtain-the-sending-progress-of-asynchronous-sending-of-enterprise-session.md)接口和[获取工作通知消息的发送结果](0771-gets-the-result-of-sending-messages-asynchronously-to-the-enterprise.md)接口，查询工作通知消息的发送进度和发送结果。
- **搭建平台**

  卡片提供的低代码搭建平台，通过该平台可进行卡片的模板搭建、管理，卡片实例创建以及投放操作，相关链接：[卡片搭建平台](https://open-dev.dingtalk.com/fe/card)。
- **卡片模板**

  通过搭建平台创建的卡片模板样式，一个模板包含了一组卡片的布局、组件、变量的集合，相关链接：[普通卡片模板](../../05-互动卡片/02-MhNX42mFB1-模板搭建卡片/0001-card-template-building-and-publishing.md)。
- **卡片实例化**

  通过模板和模板中每个变量对应的数据做映射绑定，生成的产物即为卡片实例，基于卡片实例可以做后续的行为，例如绑定动态数据源，卡片投放，卡片数据更新，多端多人互动交互，事件回调等操作，相关链接：

  - [创建卡片](0774-interface-for-creating-a-card-instance.md)
  - [卡片平台创建卡片实例](../../05-互动卡片/02-MhNX42mFB1-模板搭建卡片/0003-create-a-card-instance-from-the-card-platform.md)
  - [开放接口创建卡片实例](../../05-互动卡片/02-MhNX42mFB1-模板搭建卡片/0004-open-the-interface-to-create-a-card-instance.md)
- **卡片投放**

  通过搭建平台或者卡片提供的开放接口将卡片实例面向钉钉的开放场域进行投递发送行为，例如在钉钉群聊场域中发送一个卡片消息，面向协作场域中投递一个待办的卡片**，**相关链接：

  - [投放卡片](0775-delivery-card-interface.md)
  - [卡片平台投放卡片实例](../../05-互动卡片/02-MhNX42mFB1-模板搭建卡片/0005-card-delivery-instance-for-card-platform.md)
  - [开放接口投放卡片实例](../../05-互动卡片/02-MhNX42mFB1-模板搭建卡片/0006-open-interface-card-delivery-instance.md)
- **卡片更新**

  通过卡片提供的开放接口更新已经投放的卡片上的数据，相关链接：[更新卡片](0776-interactive-card-update-interface.md)。
- **事件回调**

  通过卡片提供的开放接口注册回调地址，当卡片发生互动行为或者需要回源到业务拉取数据时，通过注册的回调地址请求到业务服务，进行相应的动作，相关链接：[事件回调](../../05-互动卡片/02-MhNX42mFB1-模板搭建卡片/0007-event-callback-card.md)。
- **动态数据源**

  卡片提供的一种渲染时业务数据同步策略，当业务卡片在用户端上上屏时，通过卡片绑定的动态数据源配置，实时发起动态数据请求到业务侧做数据拉取，将业务返回的数据同步渲染到卡片对应的动态数据源字段，增强业务数据到卡片渲染的及时性，实现千人千面的卡片数据展示效果，相关链接：[动态数据源](../../05-互动卡片/02-MhNX42mFB1-模板搭建卡片/0008-dynamic-data-source.md)。
- **卡片鉴权**

  基于酷应用创建的卡片支持酷应用鉴权，当卡片实例化过程中开启鉴权，在用户端侧卡片数据获取渲染之前可以做酷应用的可用性有效性的鉴权，如果卡片对应的酷应用已下架或已退订，卡片的实例将无法获取以及后续操作**。**

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/8560169661/p524925.png)
- **场域**

  基于钉钉产品功能的人和事的协同场，例如个人 Profile、群聊、单聊等**。**
