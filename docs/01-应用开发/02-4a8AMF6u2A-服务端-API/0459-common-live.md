---
title: "常见问题"
source_url: "https://open.dingtalk.com/document/development/common-live"
namespace: "development"
slug: "common-live"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "音视频 > 常见问题"
doc_id: "cvBLKNcqy3"
updated_at: "2026-12-18 17:59:42"
---

> Source: https://open.dingtalk.com/document/development/common-live
> Path: 应用开发 / 服务端 API / 音视频 > 常见问题
> Updated: 2026-12-18 17:59:42

# 常见问题

本文介绍了直播常见问题。

## **直播**

- **直播回放保存规则说明**

  - 自动保存至企业存储（推荐）

    若所在企业已开启自动保存至企业存储功能，直播结束后回放将直接存入企业存储空间里。

    ▶ 立即管理存储设置：[点击前往设置](https://oa.dingtalk.com/live_oa.htm#/liveConfig)

    ![image.png](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/7907632471/p923449.png)
  - 临时保存

    未开启自动保存时，直播回放仅保留30天，到期后自动删除。

    ▶ 查看详细规则：[直播回放保存说明](https://alidocs.dingtalk.com/i/p/Y7kmbokZp3pgGLq2/docs/gvNG4YZ7JneMzGpoT2ylk6b1V2LD0oRE?dontjump=true)

## **听记**

- **为什么超级管理员不能拉取他人个人闪记（仅本人授权）？**

  超管没有直接拉取听记能力。听记接口按照操作者实际的可见权限鉴权。A1音频下载接口目前是业务白名单限制状态，需要业务对组织加白。

## **云录制**

- **为什么开启云录制后，撰写文本为空？**

  常见的无转写文本原因：原始音频没有录制到声音，例如会议中没有开麦克风。
- **云录制储存的过期时间是多久，是否会过期？**

  会议、听记媒体文件临时存储7天。会议、听记临时存储仅限制录音、视频，转写文本不会过期。

## **ASR转写**

- **flash\_minutes\_asr\_event（听记ASR转写结果事件）事件的适用范围和需要条件是什么？**

  - 适用范围：钉钉内听记软件录音（从听记首页发起录音）。
  - 事件推送需要条件：前线对接后业务对组织加白。
- **meeting\_asr\_result\_event（视频会议ASR转写结果开放事件）事件的适用范围和需要条件是什么？**

  - 适用范围：开放接口发起的会议、开放接口发起的云录制/会议中听记。
  - 事件推送需要条件：需要通过钉钉会议的开发平台接口发起会议，或发起会议云录制。
