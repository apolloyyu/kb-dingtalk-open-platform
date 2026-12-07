---
title: "小程序可用微应用JSAPI列表"
source_url: "https://open.dingtalk.com/document/development/the-list-of-js-api-operations-that-can-be-called"
namespace: "development"
slug: "the-list-of-js-api-operations-that-can-be-called"
group: "应用开发"
tab: "客户端 JSAPI"
breadcrumb: "历史文档（不推荐） > 小程序 > 小程序可用微应用JSAPI列表"
doc_id: "SL1u4OqnUN"
updated_at: "2026-11-27 18:14:57"
---

> Source: https://open.dingtalk.com/document/development/the-list-of-js-api-operations-that-can-be-called
> Path: 应用开发 / 客户端 JSAPI / 历史文档（不推荐） > 小程序 > 小程序可用微应用JSAPI列表
> Updated: 2026-11-27 18:14:57

# 小程序可用微应用JSAPI列表

本文介绍了小程序内，支持调用的微应用JSAPI。

| **分类** | **JSAPI名称** | **接口说明** | **系统支持** | **支持范围** |
| --- | --- | --- | --- | --- |
| **免登** | [runtime.permission.requestAuthCode](0717-obtain-the-micro-application-exemption-authorization-code.md) | 获取微应用免登授权码 | - Android - IOS | - 企业内部小程序 - 第三方企业小程序 |
| **设备** | [device.base.getPhoneInfo](0725-obtain-basic-mobile-phone-information.md) | 获取手机基础信息 |
| [device.base.getUUID](0719-get-uuid.md) | 获取uuid |
| [device.base.getInterface](0726-queries-the-hotspot-access-information.md) | 获取热点接入信息 |
| [device.base.getWifiStatus](0720-get-wifi-status.md) | 获取wifi状态 |
| [device.connection.getNetworkType](0721-queries-the-network-type.md) | 获取网络类型 |
| [device.nfc.nfcRead](0727-read-nfc-chip-content.md) | 读取NFC芯片内容 | - Android |
| [device.nfc.nfcWrite](0722-nfc-data-write.md) | NFC数据写入 |
| **日期和月历** | [biz.util.datepicker](0730-date-selector.md) | 日期选择器 | - Android - IOS |
| [biz.util.timepicker](0731-time-picker.md) | 时间选择器 |
| [biz.util.datetimepicker](0732-date-and-time-selector.md) | 日期及时间选择器 |
| [biz.calendar.chooseDateTime](0735-monthly-calendar-component-select-a-specific-time.md) | 月历组件：选择某时间 |
| [biz.calendar.chooseOneDay](0733-monthly-calendar-component-select-a-certain-day.md) | 月历组件：选择某天 |
| [biz.calendar.chooseHalfDay](0734-monthly-calendar-component-select-a-date-range.md) | 月历组件：选择半天 |
| [biz.calendar.chooseInterval](0736-month-calendar-component-select-date-range.md) | 月历组件：选择日期区间 |
| **通讯录选人** | [biz.contact.complexPicker](0737-select-department-and-person.md) | 选择部门和人 |
| [biz.contact.departmentsPicker](0738-select-department-information-h5.md) | 选择部门信息 |
| [biz.contact.createGroup](0739-create-enterprise-chat.md) | 创建企业聊天 |
| [biz.contact.chooseMobileContacts](0740-select-phone-address-book.md) | 选取手机通讯录 |
| **业务** | [biz.util.share](0743-share-1.md) | 分享 |
| [biz.util.chosen](0744-drop-down-control.md) | 下拉控件 |
| [biz.clipboardData.setData](0746-copy-to-clipboard.md) | 复制到粘贴板 |
| **导航栏** | [biz.navigation.close](0749-close-the-current-page.md) | 关闭当前页面 |
| **弹窗** | [device.notification.alert](0756-alert.md) | 显示警告框，可以设置警告框的标题、内容、按钮文字等 |
| [device.notification.confirm](0759-confirm.md) | 显示确认框，可以配置确认框的标题、内容、按钮的文字等 |
| [device.notification.prompt](0758-prompt.md) | 显示可提示用户进行输入的对话框，可以配置输入框的标题、内容、提示、按钮的文字等 |
| [device.notification.vibrate](0763-mobile-phone-vibration.md) | 手机震动 |
| [device.notification.showPreloader](0760-show-load.md) | 显示加载 |
| [device.notification.hidePreloader](0761-hide-loading.md) | 隐藏加载 |
| [device.notification.toast](0757-toast.md) | 实现toast弹窗 |
| [device.notification.actionSheet](0764-actionsheet.md) | 实现actionsheet弹窗 |
| [device.notification.modal](0767-modal-pop-up-layer.md) | 实现modal弹浮层 |
| [device.notification.extendModal](0765-extendmodal-1.md) | 增强版modal弹浮层，支持自定义每一个Cell的内容 |
| [biz.util.multiSelect](0762-multiple-select-components.md) | 多选组件 |
| **会话** | [biz.chat.chooseConversationByCorpId](0768-select-session-based-on-corpid.md) | 根据corpid选择会话 |
| [biz.chat.toConversation](0769-redirects-to-a-specific-session-based-on-the-chatid-h5.md) | 根据chatId跳转到对应会话 |
| [biz.chat.toConversationByOpenConversationId](0771-redirects-to-the-specified-session-based-on-the-openconversationid.md) | 根据openConversationId跳转到对应会话 |
| [biz.chat.openSingleChat](0770-open-a-one-on-one-chat-session-with-a-user.md) | 打开与某个用户的单聊会话 |
| **电话** | [biz.telephone.call](0773-call-dingtalk-h5.md) | 拨打钉钉电话 |
| [biz.telephone.showCallMenu](0772-universal-phone-call-h5.md) | 通用电话拨打 |
| [biz.telephone.checkBizCall](0775-check-the-status-of-office-telephones-of-an-enterprise-h5.md) | 检查某企业的办公电话开通状态 |
| [biz.telephone.quickCallList](0774-make-a-single-call-option-customizable-h5.md) | 拨打单人电话选项（可定制） |
| **DING** | [biz.ding.create](0777-ding-2-0-hair-pin.md) | 实现DING 2.0 发钉 |
| **文件** | [biz.util.uploadFile](0778-upload-objects-jsapi.md) | 上传本地资源到开发者服务器 | - Android |
| **存储** | [util.domainStorage.setItem](0782-set-storage-information.md) | 设置存储信息 | - Android - IOS |
| [util.domainStorage.getItem](0783-obtain-storage-information.md) | 获取存储信息 |
| [util.domainStorage.removeItem](0784-delete-storage-information.md) | 删除存储信息 |
| **钉盘** | [biz.cspace.saveFile](0787-save-file-to-nail-plate.md) | 保存文件到钉盘 |
| [biz.util.uploadAttachment](0789-upload-attachment-to-nail-plate-select-file-from-nail-plate-h5.md) | 上传附件到钉盘、从钉盘选择文件 |
| [biz.cspace.preview](0785-preview-nail-plate-file.md) | 预览钉盘文件 |
| [biz.cspace.previewDentryImages](0788-batch-preview-of-nail-plate-pictures.md) | 批量预览钉盘图片 |
| [biz.cspace.chooseSpaceDir](0786-select-a-pin-plate-directory-h5.md) | 选取钉盘目录 |
| **图片** | [biz.util.chooseImage](0790-select-picture.md) | 拍照或者选择本地照片 |
| [biz.util.previewImage](0791-compress-images.md) | 压缩图片 |
| **地图** | [device.geolocation.get](0798-obtain-current-geographic-location-information-single-positioning.md) | 获取当前地理位置信息（单次定位） |
| [device.geolocation.start](0799-continuous-retrieval-of-current-geographic-information-continuous-location.md) | 连续获取当前地理位置信息（持续定位） |
| [device.geolocation.stop](0795-stop-continuous-positioning.md) | 停止连续定位 |
| [device.geolocation.status](0796-batch-continuous-positioning-status.md) | 批量获取连续定位的状态 |
| [biz.map.locate](0793-map-positioning.md) | 地图定位 |
| [biz.map.search](0797-map-page-supports-search.md) | 地图页面支持搜索 |
| [biz.map.view](0794-display-position.md) | 展示传入的经纬度位置 |
| **音频** | [device.audio.startRecord](0800-start-recording.md) | 开始录音 |
| [device.audio.stopRecord](0801-stop-recording.md) | 停止录音 |
| [device.audio.onRecordEnd](0807-automatic-stop-of-monitoring-and-recording.md) | 监听录音自动停止 |
| [device.audio.download](0803-download-audio.md) | 下载音频 |
| [device.audio.play](0802-playback-voice.md) | 播放语音 |
| [device.audio.pause](0805-pause-playback-of-speech.md) | 暂停播放语音 |
| [device.audio.resume](0809-resume-paused-voice.md) | 恢复暂停播放的语音 |
| [device.audio.stop](0806-stop-audio-playback.md) | 停止播放音频 |
| [device.audio.onPlayEnd](0808-automatically-stops-playback.md) | 监听播放自动停止 |
| [device.audio.translateVoice](0804-voice-to-text.md) | 语音转文字 |
| **摇一摇** | [device.accelerometer.watchShake](0810-start-a-shake.md) | 启动摇一摇 |
| [device.accelerometer.clearShake](0811-stop-a-shake.md) | 停止摇一摇 |
| **UI控件** | [ui.input.plain](0812-input-box.md) | 设置输入框基本信息 |
| **扫码** | [biz.util.scan](0820-scan-barcodes-and-qr-codes.md) | 扫条形码或二维码 |
| [biz.util.scanCard](0819-scan-business-cards.md) | 扫名片 |
| **支付** | [biz.alipay.pay](0821-payment-interface.md) | 支付接口 |
| **外部联系人** | [biz.contact.externalComplexPicker](0831-select-external-contacts.md) | 选择外部联系人 |
| [biz.contact.externalEditForm](0832-edit-external-contacts.md) | 编辑外部联系人 |
| **自定义联系人** | [biz.customContact.choose](0833-custom-radio-contact.md) | 自定义选择企业内员工或者外部联系人，支持单选 |
| [biz.customContact.multipleChoose](0834-multiple-custom-contacts.md) | 多选自定义联系人 |
| **打开新页面** | [biz.util.openLink](0836-open-link-on-new-window.md) | 打开目标页面 |
| **专属钉钉** | [biz.realm.getUserExclusiveInfo](0851-retrieve-user-information-info.md) | 获取钉钉客户端是否为专属钉钉 |
| [biz.ATMBle.exclusiveLiveCheck](0850-id-verification.md) | 实现实人人脸对比 |
