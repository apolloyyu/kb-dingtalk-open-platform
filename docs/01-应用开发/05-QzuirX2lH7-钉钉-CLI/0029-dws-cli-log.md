---
title: "更新日志"
source_url: "https://open.dingtalk.com/document/development/dws-cli-log"
namespace: "development"
slug: "dws-cli-log"
group: "应用开发"
tab: "钉钉 CLI"
breadcrumb: "更新日志"
doc_id: "JqaPUpyWXl"
updated_at: "2026-12-17 17:49:09"
---

> Source: https://open.dingtalk.com/document/development/dws-cli-log
> Path: 应用开发 / 钉钉 CLI / 更新日志
> Updated: 2026-12-17 17:49:09

# 更新日志

## **钉钉 CLI 开源**

### **版本安装/升级**

使用过程中，执行下方命令即可将 dws 升级至最新稳定版，解锁更多钉钉能力。

```
# 升级到最新稳定版
dws upgrade

# 或安装最新 beta
dws upgrade --beta

# 查看完整版本历史
dws upgrade --list
```

### **了解更多**

- 您可前往 [GitHub 仓库](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli)查看并下载最新代码。
- 如有宝贵建议或想法，欢迎提交至[许愿墙](https://docs.dingtalk.com/notable/share/form/v01eLbnj1bw1ELb0laN_dv19yqvsgs3oebp3pcjys_1qX0QQ0?source=link)，我们将尽快安排专员与您联系沟通。
- 钉钉 CLI 每周发布更新，开发者可扫描下方二维码加入"**dws 开源沟通群**"获取最新动态。

  ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/6160536871/p1094200.png)

## **2026-****12-16**

### **更新说明**

本周重点：本周主打**群聊**：引用回复能 @ 群身份、消息字段补全、聊天记录可直接导出 Markdown、按最近 N 天查消息；另有两处小更新（新邮件事件、AI 表格分页限次）。建议通过 `dws upgrade` 升级到最新版[v1.0.73](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.73)。

### 新增功能

#### **群聊：引用回复能 @ 群身份，聊天记录可直接导出 Markdown**

- **引用回复支持 @ 群身份**

  `chat +messages-reply` 新增 `--at-open-group-role-ids`，可以按群身份 ID @ 到对应角色：正文里写对应的 `<@openGroupRoleId>` 占位符，CLI 负责校验。会话业务对象为空时直接拒绝写入，不会发出半截消息；身份 ID 用 `dws chat +chat-role-list` 查。

  ```
  dws chat +messages-reply --group <openConversationId> --message-id <openMessageId> --content "<@openGroupRoleId> 请帮忙看下" --at-open-group-role-ids <ROLE_ID>
  ```
- **消息带回 @ 对象与表情回应人**

  拉消息 Shortcut 现在返回 `atOpenDingTalkIds`（被 @ 的人）与 `atAll`（是否 @ 所有人）；表情回应补上 `replyUserDetails`，含 `openDingTalkId` 与可用的 `name`——谁 @ 了谁、谁给消息点了表情，都能直接读到。消息层的 `isEmotion`、`emotionType` 也一并透传，引用、合并转发以及 `+at-me`、`+messages-list-pin` 都覆盖；缺省时省略，旧契约的 `false` 保持不变。

  ```
  dws chat +chat-messages --group <openConversationId> --page-all --format json
  ```
- **聊天记录可直接导出 Markdown**

  `--format markdown` 会展开正文与嵌套消息，适合直接把一段对话贴进文档；`--format ndjson-page` 逐行输出消息，并在最后一行给出分页、续页与失败状态，长会话流式处理不丢进度。原 `ndjson` 裸消息格式继续可用。

  ```
  dws chat +chat-messages --group <openConversationId> --format markdown
  dws chat +chat-messages --group <openConversationId> --format ndjson-page
  ```
- **按最近 N 天查消息**

  `dws chat +chat-messages --days N` 支持按最近 N 个日历日查询，不用自己算起止时间；用 `--page-token` 重复原筛选时，会沿用首次查询的时间窗，翻页不会因为时间漂移漏消息。

  ```
  dws chat +chat-messages --group <openConversationId> --days 7 --page-all
  ```

#### **其他新增**

- **新邮件事件**：`dws event consume user_mail_message_created` 可以订阅新邮件，`--email` 精确到收件地址、`--email-uid` 覆盖主地址与全部别名，事件目录同时新增 `mail` 分类。该事件需要服务端已注册对应邮件事件。
- **AI 表格分页限次**：`dws aitable +record-query --page-limit N` 给记录分页请求设上限（含小页回退），适合大表分批扫描；响应会告诉你用了几次请求、为什么停下，以及可用的续扫游标。

### **体验优化**

#### **其他体验优化**

- **钉盘与文档：一个节点，三种定位方式**

  `drive +info` 与 `doc read` 现在都接受 `--node`、`--node-id` 或 `--url` 指向同一个文档节点，从聊天里拿到的链接可以直接读，不用先换 ID。缺少节点、或别名值互相冲突时，在读取前就返回 validation（退出码 3），不会带着错节点去拉正文。

  ```
  dws drive +info --url <DOC_URL>
  dws doc read --node-id <DOC_ID>
  ```
- **聊天全量读取有余量、有交代**

  全量历史读取会按请求截止时间预留结果输出时间；页间等待或后续页把预算用尽时，返回已读结果与安全的续页信息，而不是白跑一轮、什么都不给。

#### **兼容性说明（行为变更）**

- **内置 Agent Skills 改为按产品安装升级，--mode mono 退役**

  Skills 现在统一按产品安装、升级与发布：全量安装或升级会先把旧版 `dws/` 备份、再清理原目录，出问题可以从 `~/.dws/skill-backups/` 找回。同时 `dws skill setup` 的 `--mode multi` 可以省略；旧的 `mono` 配置会直接返回退役提示，请去掉 `--mode mono` 重新执行。`dws upgrade --rollback` 只换回二进制，Skill 保持 multi 布局、不随回滚恢复。

  ```
  dws skill setup
  dws upgrade --rollback
  ```

### **问题优化**

- **消息结果可信**

  - 待办 `+overdue` 只向服务端请求未完成的待办，已完成的 OA 审批待办不再被误报成逾期，本地完成状态兜底检查同时保留（#1746）；
  - 拉消息补齐 `senderId`、`senderType`、`contact`、`flowStatus` 等字段，引用与合并转发消息同样带上；
  - 话题回复读取保留回复归属，并按消息去重；
  - 聊天发送本地附件缺失时，在调用前就返回校验错误（退出码 3），不再等到发送阶段才失败。
- **分页不空转**

  - `chat +chat-messages --page-all` 可沿服务端毫秒游标继续读取过滤后的空页，直到拿到明确的分页终态或达到分页上限；
  - `dws chat +chat-members-list` 支持显式传 `--page-all`，沿目标群游标读取用户成员，并遵守原有页数上限。
- **查询口径更清楚**

  - `oa +list-executed` 支持创建日期的 `--start/--end` 兼容拼写，并讲清「创建日期」与「审批完成日期」的区别，日期写错时给出合法样例；
  - 考勤查询接受各命令自己的用户参数写法，打卡查询接受整日日期，按天的审批查询把时间戳归一到本地日期。
- AI 表格结果更可信

  - 修复错误回执、字段可读性提示，以及创建后的等待行为。

## **2026-****12-10**

### **更新说明**

本周重点：**会议邀请事件**和**宜搭个人事件**可直接监听，并修复了**群聊引用消息解密**等问题；另有会议事件字段兼容性变更，升级前请确认。建议通过 `dws upgrade` 升级到最新版[v1.0.72](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.72)。

### 新增功能

#### **会议邀请可直接监听**

会议邀请事件可以让程序实时收到发给当前用户的会议邀请，并直接拿到入会所需的信息，不用轮询日历。

- 使用 `dws event +listen-meeting-invited` 订阅，等价于 `dws event consume user_meeting_invited --flatten`；
- 监听结果包含会议 `room_id`、邀请时间 `invite_time`、可选的邀请人昵称 `inviter_nick_name`，以及 MeetingSDK 凭据 `sdk_app_id`、`sdk_app_uid`、`sdk_expire_time`、`sdk_token`；
- `sdk_token` 属敏感凭证且默认输出：请直接把标准输出交给入会进程，不要落盘或转发；服务端未签发凭据时，整个 `sdk_*` 组不出现；
- `corp_id` 可能为空，因为邀请也可能发给会议组织之外的成员；仅出现在日历里的邀请不会触发该事件；
- 钉钉语音通话邀请仍使用 `user_voip_call_receive_invite`。

#### **宜搭个人事件一次订阅**

宜搭个人事件可以一次订阅审批任务、审批单和普通表单的 10 类事件，覆盖审批任务的创建、完成、转交，审批单的发起、抄送、完成，以及表单记录的创建、编辑、删除和评论。

- 示例：`dws event +listen-yida --duration 10m`
- 相关命令：`dws event list --category yida` 查看事件目录，`dws event schema` 查询字段，`dws event consume` 按事件码监听。

### **体验优化**

#### **其他体验优化**

- **临时凭证可直接校验**

  使用 `dws --token "$TOKEN" auth status` 可以在不写入本机配置的前提下验证临时凭证：验证通过返回已认证，并区分“认证被拒”“无法判断”和“未验证”三种情况；该命令不会保存或刷新临时凭证，适合 CI 和临时排查。
- **单聊消息发送支持直接使用成员 ID**

  `dws chat +messages-send --as user --user <成员ID>` 现在可以直接传普通成员 ID 发送单聊，不用先换成 openDingTalkId；原有 openDingTalkId 传参方式保留。

#### **兼容性说明（行为变更）**

- **会议参会人入会事件字段调整**

  `user_meeting_member_joined` 的事件结果不再包含 `member.user_id` 和 `member.corp_id`，`member` 只保留必填的 `join_time` 和可选的 `nick_name`。会议所属组织请从顶层 `corp_id` 读取；需要识别入会成员时使用 `member.nick_name`。调整后，会议组织之外的成员入会也会正常投递，不再被丢弃。

### **问题优化**

- **群聊引用消息可正常解密**

  快捷指令、智能读取和原生聊天命令在读取群聊时会解密被引用的消息；个别引用仍无法读取时按消息逐条报告，不影响其余内容返回。
- **白板追加写入校验与上传错误提示**

  白板追加内容时按已提交的修订校验，避免并发修改下写错位置；涉及 OSS 的错误会给出可读提示，遇到 403 时提示检查授权配置。

## **2026-****11-26**

### **更新说明**

本周重点：**网络出口可统一配置代理与自签 CA**、**钉钉运动新增管理员预检**，以及**日历、AI 表格等一批查询与写入修复**。建议通过 `dws upgrade` 升级到最新版[v1.0.70](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.70)。

### 新增功能

#### **开发者专属：网络出口统一配置代理与自签 CA**

新增统一的网络出口配置：认证、开放接口调用和聊天文件上传下载共用一套策略，解决只能经代理出网时“查询正常、下载或解密失败”的问题。

- 自动跟随环境变量、指定代理地址（支持 `http`/`https`/`socks5`）或强制直连三种方式，可临时传参，也可按 profile 保存；
- 内网地址可加入绕过列表（支持域名、IP、CIDR、端口和 `*`）；企业自签证书用 `DWS_CA_BUNDLE` 或 `dws config network set --ca-bundle` 信任；
- `dws config network explain` 可离线查看某个地址最终走代理还是直连；代理连不上不会自动改直连。
- 相关命令：`dws config network set`、`dws config network show --effective`、`dws config network explain --url <URL>`、`dws config network reset`
- 示例：`dws --proxy http://127.0.0.1:7890 chat message download-media <原有参数>`

#### **钉钉运动：管理员身份可预检，创建比赛支持会话 ID**

比赛运营里能不能导出、删除、审批，取决于当前用户是不是企业管理员；这次可以提前判断。创建比赛也不再必须先拿到数字群 ID。

- 新增 `dws sport org admin`：判断当前用户是否企业管理员（企业主与子管理员都算），只读、无业务入参、身份由平台注入；返回 `true`/`false`，组织服务查询失败时直接报错，不会把失败当成“非管理员”；
- `dws sport competition create` 的绑定群改为 `--group-id` 与 `--open-conversation-id` 至少提供一个（都传时以群 ID 为准），只有 `cid...==` 加密会话 ID 也能建赛。
- 相关命令：`dws sport org admin`、`dws sport competition create`
- 示例：`dws sport org admin --format json`

### **体验优化**

- **AI 外呼：任务怎么写、开场白怎么配，指引给全了**

  `dws outbound-call create` 的 Help、Schema 与 Skill 指引统一指向外呼入口，并补上任务写法：`--task` 按【角色】【任务流程】【话术示例】【重要注意事项】四个栏目填写；`--opening` 要包含问好、明确的 AI 助手身份和来电目的，以问句结尾，并与任务流程和话术示例中的开场白逐字一致。

  - 相关命令：`dws outbound-call create`

### **问题优化**

- **日历：本人邮箱共享日历不再漏查**

  - 修复个人日程查询把 `type=shared`、`privilege=owner` 的本人邮箱日历排除的问题；日历 Skill 先发现日历本，再按真实 ID 汇总本人拥有的钉钉与邮箱主日历，不再只查 primary；
  - 补齐逐本分页、来源保留、实例去重、取消状态和部分失败提示；CLI 的默认语义与 Schema 不变。
  - 相关命令：`dws calendar +agenda`
- **AI 表格：表单条件显隐、条件填色与写后核验补齐**

  - 表单题目支持条件显隐：`dws aitable form field update` 与 `dws aitable +form-field-update` 可用 `--display-condition` 设置、`--clear-display-condition=true` 清除；条件只支持一个 `and`/`or` 根节点，最多 20 个 `eq` 叶子，写完逐项回读核验；
  - 条件填色支持复选框字段，`dws aitable view update fill-color-rule --json` 可直接传 JSON 布尔；字段类型未就绪时整批不提交，不会先写一半；

  记录写入结果未知时保留只读恢复入口和附件核验状态；附件上传补齐签名请求头处理；向已有表追加导入时按目标字段名和源表头映射，不再依赖列顺序。

  - 相关命令：`dws aitable form field update`、`dws aitable view update fill-color-rule`、`dws aitable +import-data`、`dws aitable +record-upsert`、`dws aitable +record-write-result`
- **钉钉日志：模板里的自定义字段类型可以直接提交**

  - `dws report entry submit` 的 `contents[].type` 现在接受 `dws report template get` 返回的任意正整数 `field_type`（如 13、15、16），不再只允许 1/2/3/5/7/8/9；常用名称别名继续可用。
  - 相关命令：`dws report entry submit`、`dws report template get`
- **文档回读：不再被服务端补全内容干扰**

  - `dws doc read --content-format jsonml` 回读时忽略服务端补全的页面设置和空文本节点，并区分“回读失败”与“内容确实不一致”；
  - 插入图片或附件后，回执明确区分“服务端已回读”与“客户端能否显示”：网页端不显示通常是本地网络拦截了 OSS/alidocs 预览域名，回执会给出提示，不要重复插入。
  - 相关命令：`dws doc read --content-format jsonml`、`dws doc block media insert`
- **超时与写入结果：错误分得更细，重试前先回读**

  - 上游服务内部调用超时（例如固定 3 秒上限）单独标记为 `upstream_execution_timeout`，并说明 `--timeout` 只控制客户端请求，无法延长这个上限；
  - 写操作遇到可能“已执行但结果未知”时，提示先按原参数只读核对，再决定是否重试，避免重复写入。
  - 相关命令：所有写操作；具体原因看输出中的 `reason`
- **AI 外呼回查：Windows 上任务 ID 可直接复制执行**

  - `meta.operation.next_command` 里的任务 ID 现在按平台安全引用；Windows 上无法安全内联时使用 `TASK_ID` 占位符，原 ID 仍保留在 `meta.operation.id` 和业务回执中。
  - 相关命令：`dws outbound-call create`、`dws outbound-call detail`
- **白板：多行文本行距可配置并保留**

  - 白板文本支持设置多行行距，读回和 SVG 导出会保留该设置。
  - 相关命令：`dws whiteboard update`
- **在线电子表格：批量更新的位置参数报错更明确**

  - `dws sheet batch-update` 的 `update` 子操作中，`index` 只能单独更新，不能和 `name`/`title`/`hidden`/冻结行列/标签颜色混用；混用会在本地直接报错，并提示拆成两次 `update`、使用相同的 `sheet-id`；
  - 独立的 `dws sheet update` 不受影响，仍可组合更新。
  - 相关命令：`dws sheet batch-update`

## **2026-****11-19**

### **更新说明**

本周重点：**AI 语音外呼上线**、**钉钉运动比赛运营与榜单补齐**，以及 **Skill 安装新增其他Agent**。建议通过 `dws upgrade` 升级到最新版[v1.0.69](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.69)。

### 新增功能

#### **AI 语音外呼：创建外呼任务，回查状态与听记**

新增 AI 语音外呼能力：指定被叫人和任务目标，AI 按开场白发起外呼，结束后可查任务状态和听记链接。创建前支持预览，提交结果不确定时会保留任务信息，不会重复创建。

- 相关命令：`dws outbound-call create`、`dws outbound-call detail`
- 示例：`dws outbound-call create --callee '<userId>' --task '提醒明天九点开会并确认能否参加' --opening '你好，我是会议提醒助手……' --dry-run`
- 回查：`dws outbound-call detail --task-id <taskId>`

#### **钉钉运动：比赛能邀请、审批、导出，榜单和个人进度随时查**

v1.0.68 已上线步数与排行，本次补齐比赛运营动作和个人视角查询，比赛从邀请到复盘都能在命令行里完成。属于长尾能力，用 `dws sport --help` 进入。

- **比赛运营：邀请、编辑、删除、审批与导出**

  - 邀请员工或目标群参赛，两者至少提供一个；工号保持字符串原样；
  - 编辑比赛传完整 `--request` 对象（支持 `@文件`），保留数值与显式 null，漏字段会直接拒绝，避免误清空配置；
  - 删除不可恢复；审批同意会补发广播；两类操作执行前都会确认，也不会自动重放；
  - 比赛数据导出提交后返回 pending 与真实任务 ID，可按 ID 点查 PROCESSING/SUCCESS/FAILED，并拿到钉盘链接；步数报表只报告受理成功，文件由钉钉异步投递，不自动等待或下载。
  - 相关命令：`dws sport competition invite`、`dws sport competition update`、`dws sport competition delete`、`dws sport competition audit`、`dws sport competition export`、`dws sport competition export-task`、`dws sport step export`
- **榜单与个人进度：TopN、全员排行、我参与的期次**

  - 查企业启用中的比赛、TopN 榜（含本期总榜）、全员分页排行榜；
  - 查我的比赛与可参与数量、我参与过的期次与总数、活动详情与我的报名状态、我的达标进度。
  - 相关命令：`dws sport competition list`、`dws sport competition rank-top`、`dws sport competition ranking`、`dws sport competition my-list`、`dws sport competition my-can-join-count`、`dws sport competition my-participated`、`dws sport competition my-participated-count`、`dws sport competition activity-detail`、`dws sport competition my-achievement`
  - 说明：这批只读命令不需要 `--yes`；企业与个人身份由平台注入，不接受 `--user-id`/`--corp-id`，也不能查看他人的个人视角数据。

#### **Skill 安装新增更多Agengt**

Skill 可以直接装到更多Agent：安装器和升级会自动识别 `~/.workbuddy`（或用 `WORKBUDDY_CONFIG_DIR` 指定目录），沿用现有共享 Skill 链接，链接不可用时复制兜底。

- 相关命令：`dws skill setup --target workbuddy`、`dws skill install <skillId> workbuddy`

### **体验优化**

#### **其他体验优化**

- A2UI 卡片可引用原消息

  `dws chat message send-a2ui-card` 发送卡片时可以引用原消息，回复场景不必再单独补一条文字说明。

  - 相关命令：`dws chat message send-a2ui-card`
- **A2UI 图表卡片支持离线预设与生成**

  `dws aicard chart` 可以在本地查找图表预设、解释预设用法并生成图表卡片，不必先发到会话里试。校验会区分“完整新卡”和“延迟注入数据的模板”，模板类卡片不会被误判。

  - 相关命令：`dws aicard chart list`、`dws aicard chart explain`、`dws aicard chart build`
  - 示例：`dws aicard chart build --file <spec.json> --out <new-card.json>`
- **入群审批一条命令处理通过、删除、忽略、拒绝与拉黑**

  `dws chat +chat-audit-join` 的 `--status` 支持五种审批动作：`AuditApprove`（通过）、`AuditDelete`（删除）、`AuditIgnore`（忽略）、`AuditRefuse`（拒绝）、`AuditBlock`（拒绝并拉黑）。先拉起待处理申请拿到记录 ID、申请人和邀请人，再逐条处理。

  - 相关命令：`dws chat +chat-list-join-requests`、`dws chat +chat-audit-join`
  - 示例：`dws chat +chat-audit-join --group <openConversationId> --record-id <recordId> --applicant <userId> --inviter <userId> --status AuditApprove`
- **白板可插入本地图片并读回校验**

  `dws whiteboard +insert-image` 支持给独立白板或文档内嵌白板插入本地 PNG/JPEG，插入后读回校验结果。内嵌白板需传承载文档的 `--node` 和真实的 `--part-id`；上传回执会保留在本地，提交或校验状态不明时按回执核对，不会重复上传。

  - 相关命令：`dws whiteboard +insert-image`
- **表格类：错误提示更清楚，AI 表格翻页更大**

  - **在线电子表格：** `dws sheet info` 遇到空值、非对象或无效 JSON 时返回结构化错误，不再给含糊提示；
  - **AI 表格：** 普通记录查询支持更大的服务页，分页不完整时会返回明确的恢复指引，不会把半页结果当成完整数据。
  - 相关命令：`dws sheet info`、`dws aitable record query`
- **钉钉语音通话事件：入会凭据读取更稳**

  读取钉钉语音通话事件时，主叫标识优先读新的 `callerUserId`，同时兼容旧的 `callerUid`；事件会带出非敏感的应用 ID（`sdk_app_id`）和过期时间（`sdk_expire_time`）。数字员工需要动态 token 入会时，显式加 `--include-voip-sdk-token`（仅配合 `--as user`）；默认输出仍会移除 `roomCode` 和 token。

  - 相关命令：`dws event consume --as user --include-voip-sdk-token`

#### **兼容性说明（行为变更）**

- **事件消费的群参数不再接受逗号分隔**

  `dws event consume --group` 现在只接受单个群，传逗号分隔的多群会在提交订阅前直接报参数错误。需要监听多个群时，改为对每个群分别运行一次。

### **问题优化**

本周无。

## **2026-****11-11**

### **更新说明**

本周重点：**钉钉运动**能力接入，企业步数、排行榜和比赛都能查能建；**开放平台应用事件**支持自建定义从草稿管到上线；**Windows 上多个 Agent 可以各用各的登录状态**；同时加固**聊天消息读取**与**AI 表格结果**的可靠性。建议通过 `dws upgrade` 升级到最新版[v1.0.68](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.68)。

### 新增功能

#### **钉钉运动：企业步数、排行榜和比赛都能查能建**

新接入企业运动健康（钉钉运动）能力，共 21 个子命令，覆盖开通状态、企业/部门/员工步数、比赛发起与效果统计。前提是企业已在钉钉客户端开通运动步数榜，比赛还需要开通运动健康服务。属于长尾能力，不在 `dws --help` 一级列表里，用 `dws sport --help` 进入，或在 dingtalk-misc Skill 里按「钉钉运动」找到说明。

#### **步数与排行：企业、部门、员工都能看**

先查企业有没有开通步数榜，再看单日步数概况和区间总步数；员工排行支持日/周/月，部门和部门内员工排行支持周/月，用 `--cursor` 和 `--size`（1~100）翻页。某个员工或部门想看多日明细，一次可以传 1~30 个日期。企业没开通步数榜时，状态查询会直接返回 false，排行返回空列表。

- 相关命令：`dws sport org status`、`dws sport step org-info`、`dws sport step org-total`
- 排行与明细：`dws sport step emp-ranking`、`dws sport step dept-ranking`、`dws sport step dept-emp-ranking`、`dws sport step emp-info`、`dws sport step emp-infos`、`dws sport step dept-infos`
- 示例：`dws sport step emp-ranking --stat-date 20261110 --stat-type W --cursor 0 --size 20`

#### **比赛：发起、查规则和期次、开赛播报、看效果**

可以创建固定不循环的步数、跑步或综合运动挑战赛，查比赛配置、规则和当前/下一期，开赛时往群里发播报，并统计报名、每日参与、累计参与、达标和趋势。创建比赛和开赛播报都是写操作，执行前会要求确认；比赛创建后不能删除，同一个规则重复播报会重复打扰群成员，操作前请确认好对象。

- 相关命令：`dws sport competition create`、`dws sport competition config`、`dws sport competition rule-detail`、`dws sport competition instances`、`dws sport competition current-instance`、`dws sport competition next-instance`、`dws sport competition announce`
- 统计命令：`dws sport stats signup`、`dws sport stats participants-daily`、`dws sport stats participants`、`dws sport stats reached`、`dws sport stats trend`
- 说明：所有子命令都支持 `--dry-run`，先看要调用的工具和参数，不会真的发出去。

### **体验优化**

- **Windows 上多个 Agent 各用各的登录状态**

  同一台 Windows 机器跑多个 Agent 时，用 `DWS_KEYCHAIN_DIR` 给每个 Agent 指定独立的凭据空间，登录、执行命令、退出和重置互不影响。它需要和 `DWS_CONFIG_DIR` 成对设置，并在每次调用时传同一个 Agent 专属的绝对路径；凭据仍保存在注册表里，不会作为文件写进这个目录。不设置时沿用原来的注册表位置，已有登录不受影响；升级后第一次设置会进入新的空间，需要重新登录一次。

  - 相关变量：`DWS_KEYCHAIN_DIR`、`DWS_CONFIG_DIR`
  - 说明：在 macOS、Linux 和 OpenHarmony 上，`DWS_KEYCHAIN_DIR` 仍然是加密文件的存放目录，用法不变；`DWS_DISABLE_KEYCHAIN` 依旧只对 macOS 生效。

### **问题优化**

- **聊天消息读取更可信**

  - **解密失败给出具体原因**：策略查询失败、组织未开启加密、加密开关关闭分别报出，批量解密失败会按消息保留 `messageId` 和 `conversationId`，不再只给一条不知道属于哪条消息的报错；
  - **分页读取不再把不完整当完整**：单聊全量读取和智能读取在解密失败、分页成功时仍标记为不完整，`dws chat +messages-mget` 等原子读取补齐 `decryptAllowedCount`；分页未知时不再声称分页完整，DING 列表允许游标递减但不重复；
  - **策略响应缺字段不再被读成“未开通”**：只有不含任何策略字段的纯成功回执才按关闭处理，缺少 `mode` 但带有原因、提示或错误信息的响应直接失败。
- **AI 表格结果更可信**

  - **写入丢响应后能恢复原操作**：含创建的 `dws aitable +record-upsert` 会在发送前保存原 token、对象身份和目标信息，保存失败就不发送；超时后按原信息只读核对，不重复写入；
  - **结果未知不再误报失败**：`dws aitable +record-write-result` 收到 `unknown` 回执时返回 `pending`，并保留只读恢复方式，不把未知结果当成失败或未写入；
  - **链接交付更完整**：`dws aitable base list` 和 `dws aitable base search` 保留每个对象的导航字段；新建后返回的具名完整链接原样保留 URL 编码，可以直接转发；面向填写者的场景不会给出管理页链接。
- **钉钉文档内联图片可以正常预览**

  - 上传回执带资源 ID 时，内联图片会写入 `extraData.resourceId`；同时兼容不带资源 ID 的旧回执，其他依赖资源 ID 的写入仍然严格校验。
- **重要兼容性变更**

  - **更新考勤组成员必须声明成员范围**：`dws attendance group update-members` 现在必须显式传入 `--member-join-policy SPECIFIC_USERS`，不传会直接报参数错误。更新已有脚本时，把人员和部门变更项与这个参数一起传。
  - **钉钉表格批量改样式一次最多 20 项**：`dws sheet range batch-set-style` 的 `--ranges` 和 `--batch` 统一为最多 20 项，与服务端单次批量上限一致。超出会在本地直接返回参数错误（退出码 3），需要拆成多批提交；合法输入仍然一次提交，任一项失败整批回滚。
  - **AI 卡片默认允许转发**：`dws chat message send-a2ui-card` 现在默认带 `supportForward=true`。需要禁止转发时显式传 `--support-forward=false`；显式传 `--support-forward=true` 仍然有效。数字员工回复仍按各自的 `--reply-card-forward` 设置执行，审批卡片仍然不可转发。

## **2026-****11-04**

### **更新说明**

本周重点：新增**听记与日历个人事件订阅**，让 Agent 在听记生成、日程变化时第一时间通知你；同时带来**AI 卡片模板化管理**、**AI 听记模板与标签**、**AI 表格链接直达**，并补齐开放平台 H5 应用管理和文档块区间替换。建议通过 `dws upgrade` 升级到最新版[v1.0.67](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.67)。

### 新增功能

#### **事件订阅：听记生成、日程变化都能收到通知**

新增三类通知：一条听记创建完成、默认纪要第一次生成，以及日历事件被新建、修改或取消。Agent 订阅后，事情一发生就能通知你，再按需去读取详细内容。听记通知只告诉你哪条听记有动静，不包含正文或纪要内容，收到后需要再用听记编号去查；日历通知可以只看某个日历，也可以只看新建、修改、取消中的某一类。

- 相关命令：`dws event list --category minutes`、`dws event schema user_minutes_summary_generated --flatten`、`dws event consume user_calendar_event_changed --calendar-ids <ID> --change-types eventUpdated --flatten`

#### **AI 卡片：卡片样式存云端，发送更灵活**

- **卡片样式存到云端**

  把一套做好的卡片样式存到云端，会得到一个模板编号。以后按编号和版本就能取回这套样式，也可以在同一个模板下继续发布新版本，方便反复使用和迭代。保存前会先检查模板是否完整、能不能正常显示成一张卡片。模板只保存样式，发卡片仍是单独一步。

  - 相关命令：`dws aicard template create`、`dws aicard template get`、`dws aicard template update`
  - 说明：模板文件为不超过 768 KiB 的 JSON；使用时需要指定模板服务（`--mcp-id` 或环境变量 `DWS_AICARD_TEMPLATE_MCP_ID`），没有默认值。
- **发卡片能加兜底说明、能转发、能 @ 人**

  发卡片时，可以给卡片配一句兜底文案：卡片加载不出来时，用户看到的就是这句话。还能决定这张卡片允不允许被转发。在群里发卡片时，可以直接 @ 指定同事，或者 @所有人，单次最多 @ 100 人。发之前可以先校验卡片格式，或先发给自己预览一下，确认 @ 的人有没有写对。

  - 相关命令：`dws chat message send-a2ui-card`、`dws aicard lint`、`dws aicard preview`
  - 新增参数：`--summary`（兜底文案）、`--support-forward`（允许转发）、`--extension`（附加信息）、`--at-open-dingtalk-ids`（@ 成员）、`--at-all`（@所有人）

#### **AI 听记：纪要模板和标签都能自己管**

- **纪要模板自己管**

  可以查看系统自带的纪要模板，也能创建自己的模板：写好标题和希望纪要怎么总结的提示词，之后反复使用。个人模板可以修改、删除，还能把某个模板设为以后新建听记时的默认模板。

  - 相关命令：`dws minutes template list-system`、`dws minutes template list-custom`、`dws minutes template create`、`dws minutes template update`、`dws minutes template delete`、`dws minutes template set-default`
- **听记标签自己加**

  可以创建、删除自己的标签，也可以给一条听记一次加上或去掉多个标签。标签名最多 50 个字，一次最多处理 20 个标签。如果之前配置了知识库同步，给听记加标签时可能会顺带触发同步。

  - 相关命令：`dws minutes tag create`、`dws minutes tag delete`、`dws minutes tag add`、`dws minutes tag remove`

#### **AI 表格：一条链接定位对象，建完直接拿打开链接**

- **一条链接就能定位到具体对象**

  拿到一条 AI 表格链接，现在能认出它指向的是整张表、某个视图、某条记录、某个字段、表单、应用页面、仪表盘还是自动化流程，并给出后续命令要用的编号。加上 `--verify` 还能顺便确认这个对象确实存在、确实属于链接里说的那张表。只有 App 链接没有只读的核验方式，会直接告诉你验证不了，而不是冒险去新建一个 App。

  - 相关命令：`dws aitable +url-resolve --url <URL> --verify`
- **建完就能拿到打开链接**

  新建 Base、表、字段、仪表盘、表单、应用或导入数据后，结果里会直接带上这个对象的打开链接，以及它所在 Base 和表的链接，方便点开确认。

  - 相关命令：`dws aitable base create`、`dws aitable table create`、`dws aitable field create`、`dws aitable dashboard create`、`dws aitable form create`
- **写记录可以直接写字段名**

  批量新增或修改记录时，字段那一栏既可以用系统给的字段编号，也可以直接写表里唯一的字段名，写起来更直观。字段名要和表里一致，仍建议优先用编号。

  - 相关命令：`dws aitable record create`、`dws aitable record update`

#### **钉钉文档：整段替换，按位置插入**

改文档时，可以选中一段连续的顶层内容，一次性替换成新的文字或结构，不用一块一块改，也不会只改成功一半。插入内容时，可以指定插到第几个块之前，想放哪儿就放哪儿。两种操作都支持直接传 Markdown，也支持传更精细的 JSONML 结构。

- 相关命令：`dws doc block update --start-block-id <ID> --end-block-id <ID>`、`dws doc block insert --index 2`

### **体验优化**

- **传大文件时，等待时间由 --timeout 统一控制**

  `--timeout` 现在同时管普通请求和文件上传：上传最少等 5 分钟、最多等 24 小时。邮箱、钉盘、待办、审批里的文件上传都按这个时间执行，不会传一半提前中断，也不会一直卡着不返回。

  - 适用命令：`dws mail`、`dws drive`、`dws todo`、`dws oa` 中涉及文件上传的子命令
  - 示例：`--timeout 600`
- **白板写失败会告诉你下一步怎么办**

  白板写入出错时，报错会直接说明该怎么做：是内容格式不对要改，还是版本冲突要重新取最新版本，或者结果不确定要先查一下再决定。

### **问题优化**

- **内容为空不再崩溃**：修复了部分命令在内容为空时直接崩溃的问题。

## **2026-10-28**

### **更新说明**

本周重点：**支持脑图创建**、**AI 表格高级权限与成体系搭建**、**凭群号或邀请链接申请入群**三大方向，同时权限管理改版升级，使用钉钉DWS CLI更安全。建议通过 `dws upgrade` 升级到最新版[v1.0.66](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.66)。

### 新增功能

#### **脑图：独立创建，主题增删改查**

新增独立脑图能力：可以创建带页面、主题和层级的脑图文件，也可以查询主题树、新增子主题、修改主题文字、删除主题（连同整个子树一起删）。独立脑图与知识库空白脑图文件、AI 听记内置思维导图是相互独立的入口，按需选择。

- 相关命令：`dws mind create`、`dws mind node list`、`dws mind node create`、`dws mind node update`、`dws mind node delete`

#### **AI 表格：角色成员精细管，整套 Base 一次搭**

高级权限的自定义角色现在可以管成员了：追加或整体替换角色成员、复制角色配置、查某个用户实际命中哪些角色；搭一整套 Base 也有了计划化方式——按依赖顺序一次建好多张表、字段、视图、记录和图表，中断后能从断点续跑。

- **高级权限角色成员**

  对开启高级权限的 Base，可以给自定义角色追加成员或整体替换成员、复制一个角色的配置（不复制成员）、查询某个用户实际命中哪些角色，成员变动即刻生效到对应角色的可见范围。

  - 相关命令：`dws aitable +role-members-add`、`dws aitable +role-members-update`、`dws aitable +role-copy`、`dws aitable +role-query-user`
- **一张计划表搭出整套 Base**

  新增按依赖计划搭建 AI 表格：在一个 JSON 计划文件里按顺序声明多张表、字段、视图、记录、图表布局和 AI 任务，CLI 逐步执行，每一步写完都读回核对真实结果；中途中断会保存检查点，之后可以从断点继续，也可以只做只读续验、确认已建到哪一步。

  - 相关命令：`dws aitable +build-plan --plan plan.json --checkpoint task.json`、`dws aitable +build-plan-verify`（只读续验）、`dws aitable +build-plan --resume`（断点续跑）
- **批量读、图表模板与 AI 字段**

  批量读取记录增加了边界保护，一次读取有明确的数量上限；建图表可以先取对应图表类型的官方模板、再批量创建；AI 字段现在可以直接配置提示词并一键运行整列或指定记录，字段也支持分组管理。

  - 相关命令：`dws aitable +read-batch`、`dws aitable +chart-templates`、`dws aitable +charts-create`、`dws aitable +field-run-ai`

#### **群聊：凭群号或邀请链接申请入群**

不用先找人拉群了：输入数字群号即可申请加入（需要管理员审批的群会返回"待审批"结果）；拿到群邀请链接也能直接查到这个群并申请入群，链接里的凭证信息不会明文显示在结果中。

- 相关命令：`dws chat group join-by-group-id --group-id <群号>`、`dws chat group join-by-invite-url --invite-url <邀请链接>`

#### **聊天：全部会话一键翻到底**

`chat list-all-conversations` 新增 `--page-all`：自动连续翻页、直到读完全部会话，还可以限制最多读多少页、每页多少条以及页与页之间的等待时间；不加该参数时保持原来的单页行为不变。

- 相关命令：`dws chat list-all-conversations --page-all`

#### **MCP 市场一搜就有**

新增 `dws mcp market search`：按名称关键词搜索钉钉 MCP 市场，返回每个 MCP 的编号、名称、描述、服务名、提供方、是否官方、是否收费，搜到后可以直接衔接查询它的工具清单和接入地址。支持 `--limit` 控制单页数量、`--cursor` 续页；只覆盖已上架市场的 MCP，企业内发布但未上架市场的搜不到。

- 相关命令：`dws mcp market search`、`dws mcp published tools <mcpId>`、`dws mcp url get <mcpId>`

#### **开放平台：应用可见范围可查可设**

企业内部应用和三方应用的可见人员范围现在可以查询和设置。设置是全量替换语义：这次没传进去的原有范围会被移除，所以改之前先用 get 拿到完整集合再一起传入。命令支持先本地预览（`--dry-run`）、再服务端预检（`--precheck-only`，只出计划不写入）、确认后正式执行，避免误删可见范围。

- 相关命令：`dws dev app scope get`、`dws dev app scope set`

#### **安全升级：权限管控更精细**

DWS CLI 权限管控体系完成安全升级，新增「组织级 → 渠道级 → 人员/权限项级」三层管控，每一次 CLI 调用均经由认证与权限校验，管理员可按需收紧至最小权限，确保数据安全可控。

- **组织总开关**：控制组织成员是否可通过 DWS CLI 访问个人数据，默认开启；关闭后所有渠道立即阻断、已登录会话即刻失效。
- **Agent 渠道管控**：按渠道独立管控权限——千问办公（与钉钉深度集成，默认开启）、其他渠道（Codex、Cursor 等第三方 Agent，默认关闭）、企业自建 Agent（可单独「添加」为独立渠道，实现精细化管控）。未添加的自建 Agent 统一归入"其他渠道"，默认不可用。
- **CLI 管控配置**：按业务域（群聊、通讯录、文档、日历、AI 表格、OA 审批等）逐项设置可用范围，每项权限标注风险等级（低/中/高），支持全员可用或指定人员，实现最小权限原则。
- **操作日志**：组织维度下可查看所有成员的 CLI 调用记录（成员、指令、成功/失败），用于安全审计与异常定位。
- **成员权限申请**：管理员可选择性开启申请通道（默认关闭），范围外成员可主动发起使用申请，审批通过 OA 流程完成，开通结果可追溯。

详见文档：[钉钉DWS权限管控指南](0003-dws-permission-management-guide.md)。

### **体验优化**

- **表单分享：更新后逐项核对实际生效配置**

  更新 AI 表格表单分享后，CLI 会逐项读回权限、匿名填写、查看范围、通知、时间和封面等配置，与服务端实际生效的值比对：不一致就明确报"部分失败"，不会把没生效的配置说成成功；本地上传封面后配置更新失败时，整条命令不再自动重试，也不会重复上传封面。

  - 相关命令：`dws aitable +form-share-update`、`dws aitable +form-share-get`

### **问题优化**

- **限流错误说人话**：触发服务端限流时，错误信息会明确说明"当前请求频率过高、本次请求被限流"，并提示等待 10 秒后重试；其他错误码保持原有处理。
- **npm 安装更稳**：支持 `DWS_NO_SKILLS=1` 只装二进制、不装技能包；技能缓存刷新失败不会再把已经装好的 CLI 和技能一起回滚；安装包里没有可用技能且没有本地来源时会明确报安装失败，不再误报"安装成功"。
- **文档创建去掉重复标题**：`dws doc +create` 创建文档时，如果正文第一个一级标题和文档名重复，会自动去掉这个标题再写入，文档里不再出现两个一模一样的标题；其他标题、代码块里的内容不受影响。

## **2026-10-20**

### **更新说明**

本周重点：**通讯录好友体系开放**、**聊天图文消息一条发**、**OA 审批图片控件上传**三大方向，同步新增群公告静默发布与新人必看、AI 卡片标准输入与预览摘要自定义、版本更新检查等能力。建议通过 `dws upgrade` 升级到最新版[v1.0.65](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.65)。

### **新增功能**

#### **通讯录：好友体系开放**

- **好友关系全流程命令**

  新增 6 个好友快捷命令：好友清单、查看收到的申请、发送申请、同意、拒绝、删除好友；发送、同意、拒绝、删除均需确认后才执行，删除好友为高风险操作、须二次确认。配套两个可订阅事件：收到好友申请（申请方标识、备注、来源、申请时间）与好友添加成功（好友标识、姓名、建立时间、主动/被动方向），订阅后即可实时感知好友动态，无需轮询。

  - 相关命令：`dws contact +friend-list`、`dws contact +friend-request-list`、`dws contact +friend-request-send`、`dws contact +friend-request-accept`、`dws contact +friend-request-reject`、`dws contact +friend-remove`
  - 事件 key：`user_contact_friend_request_received`、`user_contact_friend_added`

#### **聊天：图文消息一条发**

发消息时可以在正文里直接引用本地图片：CLI 自动把图片上传，并与文字合并成一条图文消息发出，文字和图片一起到达，不用分两条发。图片上传失败时整条不发并明确报错，不会发出缺图的消息；支持发送前预览，最多三张图片同时上传。

- 相关命令：`dws chat message send`、`dws chat +messages-send`
- 示例：`dws chat message send --open-dingtalk-id <openDingTalkId> --content '这是架构图 ![架构图](./arch.png)'`

#### **OA 审批：图片控件上传**

新增图片上传命令：检查本地图片、超过 2MB 自动压缩，上传后返回图片编号，填进审批单的图片控件即可提交；同步修正联系人控件的取值格式与部门 ID 的核验指引。

- 相关命令：`dws oa approval image upload`

#### **群公告：静默发布与新人必看**

创建和编辑群公告支持 `--no-card` 静默发布与 `--must-read` 新人必看；不需要时把对应参数设为 `false` 即可关闭。

- 相关命令：`dws chat group notice create`、`dws chat group notice edit`

#### **AI 卡片：长正文标准输入与预览摘要自定义**

- **标准输入读取**：卡片内容很长时，用 `--content -` 改从管道读入，不受命令行参数长度限制。
- **预览摘要自定义**：发卡命令支持 `--summary` 自定义会话列表里显示的预览文字，不传则用默认文案。
- 相关命令：`dws chat message send-a2ui-card`、`dws chat message update-a2ui-card`

### **体验优化**

- **版本检查与未知命令纠错**

  `auth status`、`version` 与 `--version` 显示当前版本与更新检查结果，默认经 npm Registry 查询、可缓存也可关闭；命令拼错且有明确纠正建议时直接提示、不联网。

  - 相关命令：`dws auth status`、`dws version`、`dws --version`
- **升级链路重构**

  查更新默认走 npm Registry，不再受 GitHub API 限额影响；独立二进制可自更新、无需 npm 或 Node.js，v1.0.65 起只下载当前平台的安装包与技能包，下载量更小、校验更严格。

  - 相关命令：`dws upgrade --check`、`dws upgrade --dry-run`（展示预计下载量）、`dws upgrade --skip-skills`（省去技能包下载）

### **问题优化**

- **AI 表格写入**：写入结果不确定时不再自动重试，可凭原样保留的 clientToken 只读核对实际结果，避免重复写入；建表、建字段会等结构真正生效再返回，超时或取消不会重复创建；查询与批量更新共用同一套筛选校验，Help 与 Skill 说明同步统一。
- **日历、白板与 AI 卡片**：日历写入后读回核验时区与忙闲，读回失败时保留已写入的结果、不会重复写入；白板在预览或保存前先校验节点格式，错误提前暴露；AI 卡片更新兼容性检查更完善，沿用服务端返回的卡片标识。
- **升级版本比较**：`dws upgrade`、`dws upgrade --check` 与 `dws doctor` 比较版本时忽略 `+` 后的构建后缀，修复版本号带 `+` 时误报可升级或漏报新版本。
- **消息转话题下线**：`chat thread promote` 下线，历史调用返回 `command_retired`，帮助与 Skill 不再推荐；已有消息转话题暂无等价替代，新建话题请改用 `chat thread send`，回复已有话题请改用 `chat thread reply`。

## **2026-10-03**

### **更新说明**

本周重点：**创建AI卡片全链路上线**、**创建数字员工管理**、**白板预览**、**OA 审批模板创建与更新**四大方向，同步新增通讯录与邮箱查人、考勤审批辅助、云盘与知识库分享范围管理、AI 表格访问密钥管理与写入结果恢复等能力。建议通过 `dws upgrade` 升级到最新版[v1.0.63](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.63)。

### **新增功能**

#### **AI 卡片上线**

AI 卡片（A2UI）是钉钉会话中的可交互富卡片：一张卡上可组合文本、按钮、输入框、进度面板等组件，数据与流转状态随任务推进动态刷新，适合 Agent 汇报任务进度、展示执行结果等场景。创建一张卡片分四步：编写卡片文件 → 本地校验 → 预览渲染效果 → 发送并持续更新。

- **卡片的创建**

  卡片文件是一组按顺序执行的 JSON 消息（保存为 `card.a2ui.json`）：新建时先 `createSurface` 声明 Catalog，再 `updateDataModel` 初始化数据、`updateComponents` 定义组件；更新已有卡片沿用原 `surfaceId`，只发变化的部分。

  编写时可安装配套卡片编写 Skill，并用 `dws aicard explain <name>` 离线查询卡片组件、函数、常用类型与 Token 字段的契约和示例，内置全部 47 个组件的最小示例均通过片段校验，不依赖本机 Python 环境。

  - Skill 安装：`dws skill setup --mode multi -s dingtalk-aicard`
  - 相关命令：`dws aicard explain`
  - 示例：`dws aicard explain Text --compact`
  - 新增参数：`--compact`（输出精简结果）
- **卡片结构校验**

  `dws aicard lint` 支持对本地卡片文件、内置样例、片段与资源做本地结构校验：`--file` 校验完整卡片文件，`--self-check` 运行内置自检，`--fragment` 校验片段，`--preflight new-card|resources` 做发送前预检，`--emit` 输出对应 A2UI 消息。本地校验只验证结构，结果中 `renderingVerified` 恒为 `false`。

  - 相关命令：`dws aicard lint`
  - 示例：`dws aicard lint --file card.json`
- **卡片预览**

  `dws aicard preview --file` 校验完整的新卡片文件并发送到当前用户单聊；`--summary` 指定预览消息摘要（默认 `Card preview`），`--dry-run` 只校验不发送。返回结果将“请求被接受”与“客户端渲染证据”分开报告（`deliveryVerified`、`renderingVerified` 为 `false`）。

  - 相关命令：`dws aicard preview`
  - 示例：`dws aicard preview --file card.json`
- **卡片发送与更新**

  `dws chat message send-a2ui-card` 可在同事单聊（`--open-dingtalk-id`）或群（`--conversation-id`）中创建并推送校验通过的卡片，内容以 JSON 字符串数组交付，发送成功后保存返回的 `bizId` 用于后续更新。两条命令自 v1.0.62 起可用。

  - 相关命令：`dws chat message send-a2ui-card`、`dws chat message update-a2ui-card`
  - 示例：`dws chat message send-a2ui-card --open-dingtalk-id <openDingTalkId> --content '<A2UI 消息 JSON 字符串数组>'`
  - 示例：`dws chat message update-a2ui-card --biz-id <bizId> --flow-status FINISH --content '<A2UI 消息 JSON 字符串数组>'`

  相关文档：

  - [DWS 创建与校验](../../05-互动卡片/03-lHGhOeTVdR-JSON-构建卡片（AI）/0015-json-card-dws-create-and-validate.md)
  - [使用示例](../../05-互动卡片/03-lHGhOeTVdR-JSON-构建卡片（AI）/0013-json-card-usage-examples.md)
  - [Agent Skill 创建与校验](../../05-互动卡片/03-lHGhOeTVdR-JSON-构建卡片（AI）/0017-json-card-agent-skill-create-and-validate.md)
  - [DWS 发送与更新](../../05-互动卡片/03-lHGhOeTVdR-JSON-构建卡片（AI）/0019-json-card-dws-send-and-update.md)

#### **数字员工（灰度中）：管理、发布、身份登录与本地接入全链路打通**

数字员工从创建、草稿、发布到身份登录、本地 Agent 接入与运行追踪全链路打通。功能灰度中，如需使用请在表单中提交相关信息：

[钉钉数字员工创建灰度申请（DWS 内&&界面功能）](https://alidocs.dingtalk.com/notable/share/form/v013BMqYy5D4dLEmqwZ_MPojg9m_23zNs0R?source=link)

- **创建、配置与发布**

  新增 `dws dingtalk-tag manage`，覆盖创建、草稿保存、发布、详情、列表与删除：创建时 `--main-program-type` 必填（`open_code` 或 `local_agent`），部门可省略，`--prompt` 为可选提示词；`--avatar-url` 支持公网 HTTP(S) 与本地图片（本地文件复用上传封装并自动回写）；响应模式缺省为 `mention_only`，更新未传时保留原值。详情查询改用 `--snapshot draft|published`（保留历史参数兼容），可见范围通过 `set-visibility` 用 `--user-ids`（`ALL` / `PARTIAL`，整表替换）。草稿配置与发布分别执行，写入不自动发布。`capability skill` 与 `capability mcp` 管理员工挂载的技能与 MCP 资源，支持 Skill ZIP 上传，选择语义为省略保留、空数组清空、非空数组替换；MCP 创建会自动追加草稿依赖。

  - 相关命令：`dws dingtalk-tag manage`（`create` / `save-draft` / `publish` / `detail` / `list` / `delete` / `set-visibility`）、`dws dingtalk-tag capability skill|mcp`
  - 示例：`dws dingtalk-tag manage create --main-program-type open_code --avatar-url ./avatar.png`
  - 新增参数：`--snapshot draft|published`、`--avatar-url`（支持本地图片）、`--prompt`（可选）
- **运行追踪**

  `dws dingtalk-tag run` 提供员工运行状态与执行轨迹查询（`run-status`、`trace`），可用 `--source-id` 与 `--source-type` 定位执行来源。

  - 相关命令：`dws dingtalk-tag run run-status`、`dws dingtalk-tag run trace`
- **员工身份登录与本地接入**

  数字员工可以以自己的身份登录，并把本地 Agent 接入钉钉：`dws dingtalk-tag manage login` 一条命令完成授权码申请、换票与 Profile 保存，不影响主管当前登录；`dws dingtalk-tag connect` 把本地 Agent 或 DSH 以该员工身份接入，支持事件处理、设备绑定与断线恢复，并提供 `status` / `stop` / `restart` 等管理子命令。

  - 相关命令：`dws dingtalk-tag manage login`、`dws auth exchange`、`dws dingtalk-tag connect`
  - 示例：`dws dingtalk-tag connect --agent-uuid <uuid> --channel dsh --daemon --alwayson`
  - 新增参数：`--agent-uuid`（必填）、`--channel dsh|codex|qoder`、`--daemon`、`--alwayson`

#### **白板：本地预览、差异确认与模板体系**

白板补上“先在本地看清楚、再确认提交”的闭环，并新增个人、团队与模板中心模板。

- **白板模板**

  `dws doc whiteboard template` 支持个人、团队与模板中心三个来源的模板创建、列表与保存：个人模板保存可用 `--node` 指定来源节点，团队模板可用 `--template-workspace` 指定模板空间。

  - 相关命令：`dws doc whiteboard template personal|team|public create|list|save`
  - 新增参数：`--node`、`--template-workspace`
- **本地预览与安全更新**

  `dws doc whiteboard render` 在本地把白板渲染为 SVG 预览，全程不联网；`dws doc whiteboard +diff` 在提交前对比变更，`+update` 用 `--expected-revision` 与 `--request-id` 防止并发覆盖与重复提交。

  - 相关命令：`dws doc whiteboard render`、`dws doc whiteboard +diff`、`dws doc whiteboard +update`
  - 示例：`dws doc whiteboard render --source board.json --output preview.svg`

#### **OA 审批：审批模板可创建、可更新**

新增审批模板创建与更新命令行： `dws oa approval template create` 与 `dws oa approval template update`（企业管理员能力）：`create` 必填 `--name`、`--schema-content`，`update` 必填 `--process-code`、`--name`、`--schema-content`、`--process-config`；也可用 `--from-document` 传入完整 JSON 文档的绝对路径整体配置，两种模式互斥。

- 相关命令：`dws oa approval template create`、`dws oa approval template update`、`dws oa approval template detail`
- 示例：`dws oa approval template create --name 报销审批 --schema-content @schema.json --dry-run`

#### **通讯录：按 dingtalkId 查询员工 userId**

`dws contact user get-by-dingtalk-id --id <dingtalkId>`（别名 `search-dingtalk`）可由 dingtalkId 换取员工 `userId`，方便串联后续接口。

- 相关命令：`dws contact user get-by-dingtalk-id --id <dingtalkId>`（别名 `search-dingtalk`）

#### **钉钉邮箱：按企业邮箱单个与批量查人**

新增 `dws mail user get --org-email` 与 `dws mail user batch-get --org-emails`：按企业邮箱单个或批量（1–100 个，自动去重）查询员工，返回匹配结果与未匹配地址。

- 相关命令：`dws mail user get --org-email`、`dws mail user batch-get --org-emails`

#### **考勤：审批提交前的时长计算与校验**

新增考勤审批辅助命令：`+calculate-approve-duration` 计算审批时长（覆盖 8 类业务类型、5 种时长口径）、`+check-companion-schedules` 校验出差/外出的配套日程、`+get-complex-overtime-setting` 查询员工生效的复杂加班设置。

- 相关命令：`dws attendance +calculate-approve-duration`、`dws attendance +check-companion-schedules`、`dws attendance +get-complex-overtime-setting`

#### **登录鉴权：不联网的只读状态快照**

`dws auth status --readonly` 不加锁、不联网、不写凭据，读取本地登录状态快照，适合脚本与只读检查。

- 相关命令：`dws auth status --readonly`

#### **钉钉云盘：节点分享范围管理**

`dws drive permission set-share-scope --node` 管理节点级分享范围（`PRIVATE` / `ORGANIZATION` / `PUBLIC`），支持角色、密码与有效期设置；仅 `OWNER` / `MANAGER` 可操作。

- 相关命令：`dws drive permission set-share-scope`
- 示例：`dws drive permission set-share-scope --node <nodeId> --dry-run`

#### **知识库：空间分享范围管理**

`dws wiki permission set-share-scope --workspace` 管理知识库空间级分享范围：`PUBLIC` 时 `--role` 仅支持 `READER` / `DOWNLOADER`；`PRIVATE` 关闭公开且不可逆；仅 `MANAGER` / `OWNER` 可操作。

- 相关命令：`dws wiki permission set-share-scope`

#### **AI 表格：访问密钥管理与写入结果恢复**

- **访问密钥管理**

  新增 AI 表格访问密钥（SQL Sheet API Key）的创建、查询与撤销命令：完整凭据仅在创建时返回，创建结果未知时先查询状态再决定是否重建，不盲目重试。

  - 相关命令：`dws aitable api-key create`、`dws aitable api-key list`、`dws aitable api-key revoke`
- **写入结果查询与恢复**

  `dws aitable +record-write-result`（只读）核对一次记录写入的实际结果：`+table-copy` 与 `+record-batch-create` 为每个批次生成 `clientToken` 并只提交一次，写入结果不确定时沿用原 `clientToken` 对账恢复，不盲目重试。

  - 相关命令：`dws aitable +record-write-result`
  - 示例：`dws aitable +record-write-result --base-id b --table-id t --client-token 123e4567-e89b-42d3-a456-426614174000 --dry-run --format json`

#### **等待能力：声明式轮询、事件与自动回退**

框架新增声明式等待（`Contract.Wait`）：`poll` 按节奏轮询、`event` 消费事件流、`auto` 先事件后轮询自动回退；声明支持的命令自动注册 `--wait` / `--wait-timeout` 框架级参数。当前尚无业务命令接入，审批/导出/批量的接入将另行发布。

### **体验优化**

- **Schema 生成、缓存与启动性能**

  Schema 内置在单一 `dws` 可执行文件中交付：支持的平台（darwin / linux / windows 的 amd64 / arm64）在安装或首次执行 `dws schema` 时由本机从实时声明生成身份，将经认证的 protobuf 分片写入共享或用户级缓存目录，后续校验摘要命中后直接读取；缓存缺失或损坏时从实时装配修复，共享缓存存在但无法加锁修复（典型为 root 只读）时回退到用户级缓存。存在插件等运行时扩展时，缓存的装配与修复由隔离子进程完成（使用未注册插件的原始环境），持久缓存保持有效且不继承插件运行时副作用，插件命令不进入 Schema 命令面。运行期每次执行保持完整、实时的命令树（根帮助渲染完整命令树，补充注册的命令与产品、工具命令一同可见），并减少元数据与初始化分配。
- **聊天消息密文解密扩展到读路径**

  智能消息读取快捷命令（`+chat-messages`、`+at-me`、`+search-msg`、`+thread-replies`）在加密策略允许时先解密第三方加密消息再投影：消息投影新增 `contentDecrypted`、`cryptoLayer`、`dingKeyVersion`（大于 0 时），payload 增加解密台账（`decryptCandidateCount`、`decryptAllowedCount`、`decryptedCount`、`decryptFailedCount`、`decryptFailures[ ]`）；单项解密失败记录台账并标记 `partial: true`，不改变退出码。策略关闭时保留密文并逐候选记录 `policy_disabled` 失败。加密策略缓存遵循服务端 TTL：同一会话在窗口内只取一次策略，不再每条消息都请求。
- **大整数 ID 输出保精度**

  解码 MCP 文本响应以及在 `--jq`、`--fields` 与格式化输出中保留超出 `float64` 精确范围的大整数 ID，不再发生精度丢失。
- **参数校验错误分类统一**

  框架自身的参数校验失败统一按验证错误处理（退出码 3），API 错误、显式退出码、取消与超时的原有语义不变；父命令遍历与 wiki 代理解析失败走同一校验边界并保留目标命令提示。必填参数缺失的报错统一为 `missing required flag(s): --name` 格式（原始错误仍作为 cause 可查）。
- **AI 搜问结果附带证据链**

  AI 搜问（`dws aisearch`）搜索结果补充证据与解析详情，配套使用说明要求先核对证据再给出结论或交接后续操作。
- **内置 Skill 与场景文档精进**

  内置 Skill 与场景文档同步精进：OA 模板写入路由从 `oa.md` 拆分为独立的 `oa-template-write.md`（渐进披露），新增连接器审批人规则 `target_connect_approval.md`，补充 50+ 个控件 schema、流程节点与选人规则子文档；数字员工可见范围文档补齐 `ALL` / `PARTIAL`，主程序类型、Skill/MCP 输入的字段契约更明确；文档列表路由覆盖 Devapp / Devdoc 流程与搜索预算；AI 搜问补充意图引导（intent-guide）与轻量配方（lite-recipes）。

### **问题优化**

- **跨平台发布**：修复 Windows SafeChat CGO 运行库崩溃与 Darwin amd64 产物无法启动的问题，发布前对签名资产静态检查并实际启动每个可执行产物。
- **消息与事件**：修复单聊引用回复误拒绝；`event consume --flatten` 为全部 7 类 OA 审批事件保留 `staff_id` 等关键字段，抄送事件提供 `cc_time`；个人 Stream 不再把系统控制帧投递为业务消息；数字员工连接改进断线重连（升级后需重启员工 worker 生效）。
- **模板与协议修复**：修正 OA TableField 的 Skill 示例；修复 Windows 自动转换 CRLF 后 AI 卡片协议哈希校验失败、卡片查询与校验命令不可用的问题。
- **登录恢复**：本地登录加密密钥缺失或旧密文确认不匹配时允许重新授权，旧密文在新凭据可用前保持不动。

## **2026-09-16**

### **更新说明**

本周重点：**Agent Skills-公共安装通道开放**、**新增白板开放、钉钉文档读写增强**、**AI 表格 Shortcut 套件与记录评论**等。建议通过 `dws upgrade` 升级到最新版[v1.0.62](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.62)。

### **新增功能**

#### **开发者专属：Agent Skills-公共安装通道开放**

Agent Skills 可以通过 npx 一键安装：确认技能清单、目标目录与同名内容处理策略后，安装按产品拆分的 `dingtalk-*` skills；all-in-one mono `dws` skill 标记为内部、不作为默认可安装项；`dws skill setup` 仍是中国区/升级/归属场景的首选通道。

- 示例：`npx skills add DingTalk-Real-AI/dingtalk-workspace-cli -g`

#### **白板：独立白板可创建、可读写、可导出**

- **独立白板创建与读写**

  白板可以脱离文档独立使用：新增基于 OpenNodes 的独立白板创建；省略 `--part-id` 时查询/更新自动面向独立白板，显式传入时保留文档内嵌流程；写入带修订版本与稳定请求 ID 守卫，并做同类型读回验证。

  - 相关命令：`dws whiteboard create-with-content`、`dws whiteboard query`、`dws whiteboard update`
- **白板导出**

  白板可以导出为图片文件：支持导出并下载 PNG/PDF 结果，可 dry-run 预览；文件名不受签名 URL 参数影响，下载前校验文件签名并原子落盘、不覆盖已有文件，失败任务保留任务 ID 与恢复指引；重定向与实际连接强制 HTTPS/443，声明与流式响应双 512 MiB 上限。

  - 相关命令：`dws whiteboard export`、`dws whiteboard export-get`

#### **钉钉文档：读写、媒体、批量删除全面升级**

- **创建带附件与确认覆盖下载**

  钉钉文档可以带确认地完成创建与下载闭环：创建文档时经确认上传本地图片或附件（普通创建入口行为不变、不接受媒体），下载时可经确认覆盖本地文件；既有媒体、预览与封面下载保留防覆盖安全契约。

  - 相关命令：`dws doc +create-with-media --media-files`、`dws doc +download-overwrite --source media|cover`
- **结构检查与媒体上传**

  钉钉文档可以先检查再写入：支持对本地与在线文档做结构检查，提供经验证的独立媒体上传，并支持可选标题回退与创建文档时的有序媒体附件。

  - 相关命令：`dws doc +script`、`dws doc +media-upload`
- **读取与编辑增强**

  钉钉文档可以精准定位与编辑：支持文件夹直查过滤、可读日期过滤、章节与正则块上下文读取、文档评论查询，以及经验证的同文档块复制与范围编辑（范围编辑按顺序执行、非原子），既有命令与别名全部保留。
- **媒体控制增强**

  钉钉文档媒体能力更顺手：支持剪贴板图片输入、附件预览/摘要选择、封面垂直定位、持久化预览输出与显式下载覆盖；标签过滤已修复，上传进度不再污染 JSON 输出。
- **内容块批量删除**

  钉钉文档可以一次删除多个内容块：`--block-id` 支持逗号分隔（单次最多 50 个），采用尽力而为语义，单个块未找到不阻塞其余删除，未找到的块在 `notFoundBlockIds` 中返回。

  - 相关命令：`dws doc block delete`

#### **AI 表格：Shortcut 套件、应用模式、记录评论、SQL 只读直查**

- **Shortcut 套件**

  AI 表格快捷操作覆盖高频全链路：支持字段/视图精确解析、有界记录读取与 NDJSON 导出、批量记录/字段创建（带读回与恢复）、App 页面与 Widget、表单、仪表盘、聚合与附件下载；既有入口与等价别名保留，不完整分页、写入校验不一致与未确认的 AI 提交回执一律拒绝而非报成功。
- **应用模式命令**

  AI 表格可以直接搭建和维护表格应用：支持应用获取与更新，页面和 Widget 的创建、查询、更新、删除与排序。

  - 相关命令：`dws aitable app`、`dws aitable app page`、`dws aitable app widget`
- **记录评论**

  AI 表格可以围绕记录展开讨论：支持评论分页查询、创建、回复、完整更新与删除，内容支持纯文本、@人员与已上传图片。
- **PostgreSQL 只读查询**

  AI 表格可以用 SQL 直接查询分析数据：支持发现逻辑表与列类型、执行只读 SELECT，含同一 Base 内多表 JOIN。

  - 相关命令：`dws aitable psql`

#### **群聊：最近会话一次拉全**

群聊可以一次拉全跨会话消息：支持按时间范围自动翻页、按会话去重聚合，返回会话名称、最新消息时间与完整性元数据；`--start` 可省略（默认取结束前 24 小时），提供总时长预算，超时或部分失败时保留已完成页并可按游标续拉。

- 相关命令：`dws chat +recent-conversations`（原 `+active-conversations` 保留为隐藏兼容入口）
- 新增参数：`--total-timeout`（默认 300 秒，范围 1-3600）

#### **日历：全天日程与在线会议选项**

日历日程可以声明全天并挂在线会议：创建/更新新增 `--is-all-day` 与 `--add-online-meeting`，布尔更新省略时保留原状态；显式切换全天状态必须同时提供开始与结束值，并按所选状态校验为日期或带时区时间。

- 相关命令：`dws calendar event create`、`dws calendar event update`

#### **OA 审批：模板管理**

OA 审批可以查询可管理的审批模板：支持模板列表与按模板编码查询表单 Schema 与流程配置，为发起审批和表单统计提供前置发现。

- 相关命令：`dws oa approval template list`、`dws oa approval template detail --template-code <code>`

#### **事件订阅：互动卡片回调事件**

事件订阅可以监听互动卡片回调：复用个人事件订阅生命周期与 IM/OA 相同的空对象过滤规则；扁平化 Schema 提供 `payload.body.actionData.context` 内的类型化回答与问题、`payload.body` 内的业务/会话/操作者字段与毫秒时间戳，未知字段保留以向前兼容。

- 相关命令：`dws event consume user_card_action_triggered`

#### **通讯录：邀请与入群申请管理**

通讯录可以管理组织邀请与入群申请：支持邀请开关、邀请审核与信息/列表查询，入群申请列表、批准、拒绝、拉黑与删除，以及部门级入群审核和企业专属账号禁用/启用。

- 相关命令：`dws contact org invite-switch`、`invite-audit`、`invite-info`、`invite-list`、`apply-list`、`apply-approve`、`apply-reject`、`apply-block`、`apply-remove`、`dws contact dept invite-audit`、`dws contact exclusive-account disable|enable`

#### **钉钉云盘：HTML 文件原生读写**

钉盘与文档空间可以像 Markdown 一样管理 HTML 文件：支持创建（字面量、`@file`、stdin、本地文件）、下载读取、整文件覆盖（带前后预览的 `--dry-run`）与字面量或 RE2 局部替换，零匹配不写入。

- 相关命令：`dws html create`、`dws html fetch`、`dws html overwrite`、`dws html patch`

#### **Markdown 文件：创建与覆盖支持主题**

Markdown 文件可以套用主题美化：创建与覆盖新增 `--theme` 参数，保留既有 Front Matter，将所选主题安全写入上传副本。

- 相关命令：`dws markdown create --theme`、`dws markdown overwrite --theme`

#### **聊天消息：密文消息可按策略解密读取**

聊天消息可以解密读取：核心聊天读路径支持策略驱动的 DING + SafeChat（安恒密盾）消息解密，并提供显式诊断入口（需管理员申请）。

- 相关命令：`dws chat crypto decrypt`

#### **HR Brain：人才池保存与成员移动**

HR Brain 可以直接管理人才池：支持创建或更新人才池（名称、描述、自动进出规则、标签），以及按工号批量将员工移入或移出人才池，写入前需确认。

- 相关命令：`dws hrbrain talent-pool save`、`dws hrbrain talent-pool move-members`

### **体验优化**

- **授权申请与拒绝提示更清晰**

  浏览器授权申请现在落到专门的"审批等待页"，轮询并在审批通过后自动跳转，重复申请幂等，回调页统一 `Cache-Control: no-store`；终端拒绝原因按"是否可申请"区分：`cli_not_enabled` 保留申请流程并提示个人数据权限未开通、审批人选择改为"选择审批人"，`user_forbidden`/`user_not_allowed` 统一为"该组织未开启 CLI 数据访问"。
- **Chat Shortcut 优先发现与对齐**

  `dws chat --help` 优先展示精选 Shortcut，完整规范目录仍可发现，重叠的原子命令帮助指向已评审的 Shortcut 所有者；补充兼容别名、创建默认值、消息上下文定位、文本与 Thread 回复、筛选排序及分页控制，严格区分空集合、不完整结果与失败，增加资源分段重试、版本校验和原子落盘。
- **单可执行文件交付与包体瘦身**

  平台运行时负载打包进 `dws` 单一可执行文件，新安装包移除 sidecar 目录树（既有安装保留发现）；构建与运行时提取移除辅助 ps 文件，单二进制包体减小；遥测 SDK 升级到 v0.4.0，完成的命令事件由有界后台进程发送，网络等待不再占用命令执行时间。
- **运行时请求上下文**

  支持打包可选运行时负载，`dws doctor` 报告脱敏后的就绪状态，受支持的业务请求会附带精简上下文元数据。

### **问题优化**

- **AI 表格可靠性修正**：记录查询空尾页正常结束分页、应用模式字段校验失败归为 `validation`/退出码 3、视图更新可持久化单个顶层 or 组、数据源更新可省略 `--source-config` 复用既有配置、并发多 profile 发现相互隔离，Agent 契约与机器输出统一到已评审结果契约。
- **AI 表格文件导入安全收紧**：上传白名单收紧为精确 OSS Bucket 主机与导入对象路径，拒绝同区域其他 Bucket、区域根域与路径式 URL，上传前阻止共享/保留地址段与特殊 IPv6 目标。
- **文档 @人写后回读误报修复**：写入含 @人链接的 markdown 不再误报 `doc_write_verification_failed`，回读改为按位置配对，@目标身份无法本地核验时如实声明 `verificationScope="partial"`。
- **日历邀请回执误报修复**：参与者响应缺用户 ID 或显示名与通讯录名不一致时不再误报 `readback_attendee_missing`，邀请显式报告 `verified=false` 并新增 `acknowledged`/`attendeesAcknowledged` 标记。
- **群聊消息读取可靠性**：区分正常有界截断与终局分页/投影/富化/下载失败，不完整读取保留部分结果与类型化重试诊断；富文本链接 URL 随标签一并保留，`messageAiSendFlag` 全程保留。
- **听记权限与导出安全**：`minutes permission add` 与 `minutes +share` 新增 `--member-staff-ids`（保留前导零工号）；导出文本移除签名凭据，区分空行动项、不支持响应与发言人任务终态。
- **OA 审批与通讯录列表契约**：审批列表 `success` 归一布尔、错误码归一 `errorCode`，兼容省略 `hasMore` 的空尾页；通讯录入群申请声明 write/destructive 安全语义并统一 cursor 分页契约。
- **登录授权与端点解析修复**：手动 OAuth/设备链接附带运行时上下文且不再追加 `lang`；恢复环境感知的 `mcpdev` 端点，`dws dev mcp` 不再报 `endpoint_not_resolved`；开源普通模式缺 AppKey 元数据时自动补全托管元数据、不改已存凭据。
- **构建、安装与调用可靠性**：官方六平台默认含 SafeChat 后端并拒绝 stub 二进制，Linux 锁定 glibc 2.17、musl 发行版下载前明确中止；MCP 调用停止隐式 HTTP 重试以防远程写重复，自动翻页取消竞态修复。
- **安全加固与危险操作门禁**：MCP 调用校验新鲜有界输入 schema、限制端点信任与重定向防止重放；Dlink 快捷目标经 `linkSourceInfo` 解析；合同归档与主体/项目/账号删除须显式 `--yes` 确认。

## **2026-08-31**

### **更新说明**

本周重点：**开放平台 MCP 服务/工具开发侧全生命周期可管理、公司标签与员工自定义字段全程命令行管理、事件订阅扩展至钉钉待办与钉钉语音通话**，群聊消息工作流全面补齐，在线电子表格批量操作扩容 2.4 倍。建议通过 `dws upgrade` 升级到最新版[v1.0.61](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.61)。

### **新增功能**

#### 开发者专属：开放平台 MCP 服务/工具的开发侧全生命周期可管理

MCP 服务开发迁移到显式命令面 `dws dev mcp`；新增 `dws mcp published` 命令组，支持检视与调用已发布的 MCP 工具——不做动态命令注入、不在本地缓存携带凭证的端点，Agent 接入 MCP 生态的方式变得可审查、可预期。

```
dws dev mcp --help
dws mcp published --help
```

#### 通讯录：公司标签可改可删、成员批量增减，员工自定义字段全程管理

- **标签（角色）管理补全**

  新增 `contact label update / delete / add-members / remove-members / update-member-scope` 五个命令：标签可修改、删除，成员可批量增减，成员可见范围可调整。

  ```
  dws contact label add-members --id <LABEL_ID> --users <USER_ID_1>,<USER_ID_2>
  ```
- **员工自定义字段管理**

  新增 `contact ext-field create / update / delete` 三个命令：组织自定义员工字段（花名册扩展字段）可全程命令行管理。

  ```
  dws contact ext-field create --name "职级"
  ```

#### 事件订阅：新增钉钉待办 + 语音通话

个人事件流从 IM 消息扩展到两个新场景，「待办一创建就让 Agent 接手处理」「来电一到就自动记录跟进（写入待办）」类自动化工作流就此成立。

- 钉钉待办的创建、更新、删除事件支持个人 Stream 订阅，含事件目录发现、创建者/执行者/参与者角色过滤与类型化扁平负载；
- 钉钉语音通话的来电邀请事件 `user_voip_call_receive_invite` 可被消费，输出扁平化 NDJSON。

```
dws event list --format json    # 发现待办 / 语音通话事件 key
dws event consume user_voip_call_receive_invite --flatten
```

#### 群聊：消息一次拉全，文件直传会话，消息一键变话题

- **会话文件上传**

  `chat conversation-file upload` 可以把本地文件上传到群聊或单聊的会话文件空间，返回可复用的 `dentryId` 与 `spaceId`，且**不发送任何聊天消息**，适合「先上传、后引用」的自动化流程；已退役的 `chat file upload` 路径保持不变。

  ```
  dws chat conversation-file upload --conversation-id <openConversationId> --file ./report.pdf --format json
  ```
- **消息列表一次拉全**

  `dws chat message list` 新增 `--page-all`：按时间边界自动翻页，合并返回一个 `messages` 数组，并附翻页页数、停止原因、下一页游标与逐页失败诊断；`--page-limit`（默认 50）、`--max-items`、`--page-delay` 控制扫描节奏。不传 `--page-all` 时与旧版单页行为完全一致。

  ```
  dws chat message list --conversation-id <openConversationId> --page-all --page-limit 50 --format json
  ```
- **消息一键升级为话题**

  新增 `chat thread promote`：把普通群里已有的消息升级为 Thread 根消息，热点消息可随时沉淀为可跟帖讨论的话题。

  ```
  dws chat thread promote --conversation-id <openConversationId> --message-id <openMessageId>
  ```

#### 表情收藏支持本地图片：来点好玩的

「在千问办公中生成组织特色表情包，然后在钉钉中使用」类玩法就此成立：`dws chat emotion favorite` 新增 `--file-path`，可直接把本地图片（jpg/jpeg/png/gif/webp/bmp，最大 10MB）加入收藏：CLI 本地校验文件、自动上传换取 mediaId 后复用收藏流程；原 `--media-id` 用法不变。

```
dws chat emotion favorite --file-path ./meme.png
```

#### 在线电子表格：批量操作扩容 2.4 倍

- **batch-update 扩容** ：`sheet batch-update` 支持的 CLI 操作从 16 个扩展到 39 个，新增输入带严格校验，服务端生成的创建 ID 保留在 `results[ ].data`，嵌套数字/布尔值安全通过 MCP 传输；
- **行列坐标统一** ：批量中的 `delete-dimension`、`move-dimension` 接受与单命令一致的公开坐标（1 基行号或列字母），本地自动换算为批量接口的 0 基索引；
- **CSV 写入保文本** ：`sheet csv-put` 新增 `--auto-convert=false`，所有非公式字段按文本原样写入（`=` 开头字段仍作公式），工号、订单号等长数字不再被转成数值。

```
dws sheet csv-put --node <NODE_ID> --sheet-id <SHEET_ID> --start-cell A1 --csv @data.csv --auto-convert=false
```

#### 钉盘：下载支持仅取链接模式

`drive download` / `download-version` 新增 `--url-only`：只返回带签名的临时下载地址与所需请求头（`downloadUrl`/`headers`，附 `fileName`/`fileSize`/`version`），不写任何本地文件，由 Agent 运行时或外部系统自行完成下载；JSON 输出中的签名 URL 保留字面 `&` 分隔符，复制即用。该模式与 `--output`/`--overwrite`/`--part-size`/`--parallel`/`--no-resume` 互斥，非法组合立即失败。

```
dws drive download --node <dentryUuid> --url-only --format json
```

### **体验优化**

#### **其他体验优化**

- **Agent 友好的帮助体系**

  根级 `dws --help` 新增 Agent Quickstart 与 Safety model 两个板块；所有 Agent 可见的叶子命令渲染完整安全语义（`effect/risk/confirmation/idempotency`）与审核过的命令选择指引，并链接到对应的内置 DWS Skill 与稳定深度文档——Agent 探索命令面的上下文更小、路由更可预期。
- **委托授权更安全**

  使用 `--principal-user-id` 委托身份时，逐工具能力校验现在携带具体操作参数：创建、上传、导入、复制/移动、权限管理、公开分享各自送出真实目标信息（文件名与大小、目标节点、目标成员、分享范围），「把文件设为互联网公开（WEB）」可在任何字节传输前被预检拒绝；权限成员新旧格式归一等价（旧 `--users` 自动转换为结构化成员）；`doc import`/`doc upload` 的 dry-run 预览与执行路径做同样的委托预检，被委托人无权限时预览直接阻断。
- **钉钉待办工作流加固**

  待办写操作统一增加严格写回执与读回验证、可执行参数约束、写 shortcut 的本地 dry-run 计划、有界列表脚本与批量创建的逐项验证台账——「批量建待办」类自动化的结果可信可审计。

#### **兼容性说明（行为变更）**

- **钉盘下载：默认存当前目录，覆盖已有同名文件需显式确认**

  `dws drive download` / `download-version` 不再强制 `--output`：缺省时按响应中的原文件名保存到当前目录；目标文件已存在（含长下载期间新出现的同名文件）时不再静默覆盖——覆盖保护在传输开始前与原子发布时双重生效——而是返回结构化错误 `INPUT_FILE_ALREADY_EXISTS` 并附恢复指引，确认覆盖请显式传 `--overwrite`。续传产物（`.dwspart`/`.dwspart.meta`）不计入冲突。
- **通讯录标签创建必须显式指定类型**

  `dws contact label create` 现在必须传 `--type role|group`：`role` 须同时传真实标签组 ID 的 `--parent-id`；`group` 创建根级标签组、必须省略 `--parent-id`（CLI 传 `parentId=-1`）。

### **问题优化**

- **消息与会话结果可信**

  - 引用回复不再误判：普通群中个人与机器人引用回复照常工作，话题圈目标继续正确阻断；
  - 消息列表结果与顶层字段对齐，编辑/撤回可直接使用稳定 `messageId`；
  - Qoder Stream 回复改为类型化文本块并透传错误详情，不再出现「钉钉已送达但本地无文本输出」。
- **云盘与文档操作稳定**

  - 并发下载互不污染：流式下载写入唯一临时文件，断点续传增加跨进程锁，第二个下载方快速失败；
  - 云盘列表/搜索/最近访问结果自动翻页拉全，拒绝仅元数据的统计结果；
  - 工作区上传授权前置：授权不通过时在任何文件传输前即被拒绝；文档导入恢复如实报告「未验证」，不假装成功；
  - Markdown 上传正确判定钉盘/文档目的地，参数校验说明更清晰。
- **AI 表格结果真实**

  - 可见性延迟不再误报「部分成功」：组合校验接受服务端真实响应形态，仅对幂等操作重试；
  - 工作流部署状态改报远端实测状态，不再镜像请求参数。
- **平台与登录可靠**

  - 考勤排班查询：仅日期输入自动展开为全天边界，倒置区间本地即拒绝；
  - 登录后自动清理无法解密的遗留凭证槽位，登录不再卡住；Windows Skill 安装不再因 ACL 差异误报失败，失败时完整回滚；
  - 认证与网络类错误统一给出可执行的 `dws doctor` 恢复入口；HRbrain 人才池分页与邮件模板草稿输入修复；
  - DING 在机器人凭证无效时快速失败，撤回不再按前缀猜测资源类型；白板更新带本地校验与已提交写入证据。

## **2026-08-28**

### **更新说明**

本周重点：**OA审批附件上传下载双向闭环、话题圈开放**、钉盘与文档工作流补齐、表格数据源接入，以及**OpenAPI 直调能力重点补齐**。建议通过 `dws upgrade` 升级到最新版[v1.0.60](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.60)。

### **新增功能**

#### 开发者专属：OpenAPI 直调能力补齐

`dws api <METHOD> <PATH>` 是调用未封装成 CLI 命令的开放平台服务端 OpenAPI 的通道，免 SDK、自有应用凭证登录后 App Token 自动获取与刷新，覆盖 `api.dingtalk.com`（/v1.0、/v2.0）与 `oapi.dingtalk.com`（/topapi）。本次重点补齐：支持从文件读取参数或请求体、单文件流式上传、分页拉取与有界二进制下载；同时收紧重定向、凭据配对与响应体大小等安全约束。

```
dws api POST /v1.0/contact/users/search --data @./request.json
```

#### OA审批附件上传 + 下载，双向闭环成立

**本周最重磅**。审批附件从"只能看"变成"能进能出"：上传侧一条命令完成"初始化上传凭证 → OSS 上传 → 提交"三步（`--file-name` 默认取文件名、`--md5` 缺省自动计算）；取件侧支持获取附件下载链接、授权当前用户下载或预览。至此"发起审批带附件 → 审批完成后取附件归档"全链路打通，Agent 可完整处理带附件的审批流。

```
dws oa approval attachment upload --file ./发票.pdf
dws oa approval attachment download-url --instance-id <INSTANCE_ID> --format json
```

#### 新增话题圈开放

群聊新增 `chat thread` 专用命令组，共 13 个命令，覆盖话题圈创建、Thread 发布、读取、回复、转发、撤回、表情回应与文字表情；参数沿用 `chat group`/`chat message` 命名（`--conversation-id`、`--topic-id` 等）。

```
dws chat thread --help
```

#### 钉盘能力补齐

- **新增容量、异步任务与通用导出能力**

  可查看企业、应用、空间三级存储用量；复制、移动、导入、导出等异步任务有统一查询入口，`copy`/`move` 在服务端返回任务时自动轮询；在线文档、表格、演示文稿可通过一个命令导出为常用格式（自动格式识别、退避轮询、可 `--async` 异步）；公开分享链接支持设密码与有效期。

  ```
  dws drive quota apps --format json
  dws drive task get --type export --id <TASK_ID> --format json
  dws drive export --node <DOC_ID_OR_URL> --export-format pdf --output ./exported.pdf
  dws drive publish set --password <密码> --expire-days <天数>
  ```
- **钉盘本地文件评论支持完整协作闭环**

  普通云盘文件支持新体系的全局评论：创建、列表、回复、修改、删除、批量查询、解决、恢复与表情回应；原生 Markdown 文件支持按全局/行内、解决状态、游标过滤查看评论列表。既有 `create`、`list` 保持兼容，新工作流请显式使用 `-v2` 入口。

  ```
  dws drive comment list-v2 --node <DENTRY_UUID> --resolve-status unresolved --format json
  dws markdown comment list --node <NODE_ID> --format json
  ```

#### 钉钉文档支持公网密码文档与历史版本读取

可读取带密码保护的互联网公开文档，并按历史版本读取任意时点内容（`0` 为初始版本）。

```
dws doc read --node <DOC_ID> --password <PASSWORD> --version <HISTORY_VERSION>
```

#### 表格类：电子表格浮动图片直传 + AI 表格数据源接入

- **在线电子表格**： 支持从本地文件直接创建或替换浮动图片（保留原 `--src` 工作流）。
- **AI 表格**： 新增 7 个数据源 shortcut，支持列出可用数据源、读取可同步字段、创建或更新数据源、触发同步及查询同步状态。

```
dws sheet create-float-image --file ./screenshot.png
dws aitable +datasource-list-sources --base-id <BASE_ID>
dws aitable +datasource-sync --base-id <BASE_ID> --table-ids <TABLE_ID>
```

#### 文档内嵌白板新增可查看并更新

可读取钉钉文档内已有白板的 OpenNodes 内容，并在确认后追加或整页更新，带稳定目标回执与精确读回验证。

```
dws whiteboard query --node <DOC_ID_OR_URL> --part-id <WHITEBOARD_PART_ID> --format json
```

#### Agoal 目标管理新增计分卡搜索

计分卡支持按关键词搜索指标与关键事项，返回计分卡 ID、实体类型、标题与归属团队，支持 `--page`/`--page-size` 分页。

```
dws agoal scorecard search-entities --keyword "业绩" --page 1 --page-size 20
```

### **体验优化**

#### 文档与权限协作更可控

- `drive`、`doc`、`sheet`、`wiki`、`markdown` 支持 `--principal-user-id` 委托身份：启用后首次按节点调用前执行能力校验，拒绝时透传服务端提示，预览（dry-run）与执行行为一致。
- 文档、钉盘与知识库的权限/成员列表支持服务端游标分页；成员授权默认不再通知（`--notify` 默认关闭）；批量移除权限或成员需确认后执行。

```
dws doc +fetch --node <DOC_ID> --principal-user-id <USER_ID>
dws drive permission list --node <NODE_ID> --next-token <TOKEN> --format json
```

#### 易用性与错误指引

日志提交 `--to-user-ids` 提升为必填（无接收人的日志对任何人不可见）；

AI 搜问与通讯录人员搜索统一走审核过的 `person` 数据源，手机号查找先规范化格式；权限被拒统一以 `AUTH_PERMISSION_DENIED` 退出并附权限申请指引，业务错误输出附带 `code`/`logId` 便于追溯。

#### 大文档写入与登录身份更可靠

长 Markdown 写入按完整块安全拆分，表格和代码块不会在单元格或围栏中间截断，写后校验以实际写入计划为基准，四条写入路径统一分块器；`refresh_token` 被拒时自动用同组织镜像令牌重试一次并双槽位回写。

### **问题优化**

#### 误报消除与结果可信

- AI 听记列表/搜索/转写的分页连续性与耗尽证据统一经 `meta.pagination` 发布；
- 日程空窗查询、待办截止时间更新不再误报失败，日志"最新一篇"查找修复首个续页即失败；
- 文档导入前先解析默认文档目标；评论表情回应收窄为钉钉官方表情名；命令拼写错误给出最多 3 个相近建议与父级 `--help` 入口。

#### **云盘旧版评论命令迁移**

`dws drive comment create`/`list` 保留旧行为，新场景请改用 `create-v2`/`list-v2`。

#### **日志提交必须显式指定接收人**

`dws report entry submit` 的 `--to-user-ids` 已变为必填，空接收人或纯分隔符在本地即拒绝。

```
dws report entry submit --to-user-ids <USER_ID_1>,<USER_ID_2> <其他原有参数>
```

## **2026-08-21**

### **更新说明**

本周 CLI 聚焦 钉盘同步、AI 表格统计、文档评论协作 及 OA/招聘/日程 等场景，正式发布稳定版 [v1.0.59](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.59)。

建议所有开发者通过 `dws upgrade` 升级到最新版。

```
# 查看产品与工具数量；定位命令后再查询 compact leaf
dws schema
dws schema --cli-path "chat +messages-send" --compact
```

### **新增功能**

#### 钉盘文件夹双向同步

- **本地与钉盘文件夹可比对同步** ：支持本地文件夹与钉盘文件夹的差异比较、拉取、推送与双向同步；仅处理常规文件，不删除任一侧多余文件。先通过 `status` 查看差异，确认后再执行同步。

  ```
  # 先查看差异，不落盘
  dws drive status --local-folder /abs/path/project --remote-folder <dentryUuid>

  # 预览双向同步计划，确认后以同参数追加 --yes 执行
  dws drive sync --local-folder /abs/path/project --remote-folder <dentryUuid> --on-conflict keep-both --dry-run
  ```

#### 钉盘文件筛选增强

- **文件列表支持类型与时间筛选** ：`dws drive list` 支持按文件/文件夹类型及修改时间筛选；使用 `--latest` 时扫描不完整会明确失败，不把不完整结果当作全局最新。

  ```
  dws drive list --folder <FOLDER_ID> --type file --start 7d --pattern "*.pdf" --format json
  ```

#### AI 表格直接统计

- **无需导出即可对记录做统计** ：支持对整表或筛选后的记录做计数、求和、平均值等；按字段分组或需去重等高级聚合时使用 `group-stats`。

  ```
  dws aitable record stats --base-id <BASE_ID> --table-id <TABLE_ID> \
    --stats '[{"fieldId":"<FIELD_ID>","statsType":"COUNT"}]'

  dws aitable record group-stats --base-id <BASE_ID> --table-id <TABLE_ID> \
    --group '[{"fieldId":"<CATEGORY_FIELD>","direction":"ASC","fieldConfig":null,"arraySplitMode":true}]' \
    --stats '[{"fieldId":"<AMOUNT_FIELD>","statsType":"sum"}]'
  ```

#### 文档评论全周期管理

- **文档与表格评论支持批量处理** ：钉钉文档和在线电子表格均支持批量查询、解决、恢复及表情回复评论；批量查询保持输入顺序并标记不存在的评论。

  ```
  dws doc comment batch-query --node <NODE_ID> \
    --comment-ref <TOPIC_ID>:<COMMENT_KEY> --format json

  dws sheet comment react-reply --node <NODE_ID> \
    --comment-key <COMMENT_KEY> --reaction "鼓掌" --format json
  ```

#### OA审批管理员查询

- **支持管理员视角查询审批实例** ：新增 `dws oa approval list-by-admin`，具备 OA 审批管理员权限时，可按模板、时间、状态和人员筛选实例。

  ```
  dws oa approval list-by-admin --process-code <PROCESS_CODE> --start "2026-08-14T00:00:00+08:00" --cursor 0 --limit 20
  ```

#### 日程分享信息获取

- **可获取日程的分享详情** ：新增 `dws calendar event share-info`，支持取回日程主题、组织人、地点和入会信息；可通过 `--calendar-id`、`--language` 指定目标日历与返回语言。

  ```
  dws calendar event share-info --id <EVENT_ID> --language zh-CN
  ```

#### 招聘职位管理

- **支持职位列表、详情查询与创建** ：可在命令行完成职位管理闭环，支持按关键词与状态筛选列表、查询详情及创建新职位。

  ```
  dws recruit job list --keyword "Java" --status open --size 20 --format json
  ```

#### 个人表情资产管理

- **支持列出、发送和收藏表情** ：新增 `dws chat emotion list/send/favorite`，让自动化流程也能在会话中复用用户的表情资产。

  ```
  dws chat emotion list --format json
  dws chat emotion send --media-id <MEDIA_ID> --group <OPEN_CONVERSATION_ID> --uuid <IDEMPOTENCY_KEY>
  ```

#### 机器人引用回复

- **Markdown 消息支持引用已有消息** ：`dws chat message send-by-bot` 新增成对参数 `--reply` 与 `--ref-sender`，实现带上下文的引用回复。

  - 相关命令：`dws chat message send-by-bot`（新增参数 `--reply`、`--ref-sender`）

### **体验优化**

#### 聊天参数兼容优化

- **推荐入口统一为长参数名** ：推荐使用 `--conversation-id` 和 `--message-id`，历史的 `--group`、`--id`、`--chat` 等参数仍保留兼容；群机器人查询继续使用 `--group`，可传入会话 ID 或唯一群名。

#### Skill安装升级优化

- **预置 Skills 统一安装路径**：统一安装到 `~/.agents/skills`，可迁移重复副本并保留自定义/XDG Home 与 OpenClaw 兼容路径。升级过程采用备份、校验与无覆盖发布，降低外接盘和并发写入时的覆盖风险。

  ```
  dws skill setup --mode multi --target codex
  dws upgrade
  ```

#### 多产品Shortcut完善

- **Wiki、听记与任务工作流补齐** ：发布经核验的 Wiki 空间、成员、节点和动态 Shortcut；为 AI 听记、钉钉任务和 Wiki 补齐参数别名、歧义拦截和端到端返回校验，让自动化调用更易写、结果更可用。

#### CLI遥测隐私保护

- 仅记录已审核命令结果与身份维度 ：不采集命令参数、输出、路径或设备指纹；如不希望上报，可设置 `DO_NOT_TRACK=1`。

  - 示例：`DO_NOT_TRACK=1 dws version`

### **问题优化**

#### 写入同步结果校验

- **修复多处"假成功"反馈**：修复钉盘 push/sync 预览准确性、AI 表格写入校验与删除计数、Wiki 动态完整性，以及任务、通讯录、AI 听记和知识库等操作的“假成功”反馈；对于无法由服务端回读证明的操作，会明确报告部分成功，而不是直接宣称完成。

#### 分页与身份校验强化

- **AI 表格记录查询保持服务端 20 条分页边界**：避免跨页读取或写后回读被误判失败。
- **AI 听记取消共享须双重确认**：确认听记存在且服务端确认目标成员后才返回成功。
- **聊天卡片更新区分请求接受与可见验证** ：保留真实 `bizId` 供后续核验。
- **文档、钉盘及聊天发送者校验收紧** ：避免模糊输入造成误操作。

## **2026-08-14**

### **更新说明**

本周 CLI 聚焦 **AI 听记**、**AI 表格**与**在线电子表格**、**IM** 与**机器人消息** 三大方向，正式发布稳定版 [v1.0.58](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.58)。

建议所有开发者通过 `dws upgrade` 升级到最新版。

```
# 查看产品与工具数量；定位命令后再查询 compact leaf
dws schema
dws schema --cli-path "chat +messages-send" --compact
```

### **新增功能**

#### AI 听记

- **音频开放能力补齐** ：27个公开 Shortcut 覆盖音频上传、下载、导出、录音、分析、分享与恢复。

  > **[!NOTE]**
  >
  > 均保留显式确认。

  - 示例：`dws minutes +upload-and-analyze --file ./meeting.mp3 --title "项目周会" --artifacts transcript,summary`
  - 相关命令：`dws minutes +detail`、`dws minutes +export-pack`、`dws minutes +record-wrap-up`、`dws minutes +share`

#### AI 表格与在线电子表格

- **工作流支持立即执行与历史追踪** ：支持定时或记录触发自动工作流，按状态/时间/分页查询历史；`executionId` 关联历史 `instanceId`。

  - 相关命令：`dws aitable workflow run`、`dws aitable workflow history`
  - 示例：`dws aitable workflow history --base-id BASE_ID --workflow-id WORKFLOW_ID --status failed --page 0 --size 50`
- **Agent 发现能力增强** ：92个 Shortcut 进入 Runtime Schema，涵盖 Base/表/记录/附件/视图/仪表盘/工作流；

  > **[!NOTE]**
  >
  > 写操作需显式确认并核验结果。

  - 入口：`dws aitable --help`、`dws schema aitable --compact`
- **在线电子表格一键创建写入样式** ：支持单表二维数据、多工作表 typed table 及可选样式；输入创建前校验、写入后回读核验，防止空文档或数据丢失。

  - 示例：`dws sheet create-with-data --name "名单" --values '[["姓名","分数"],["张三",90]]'`
- **同步导出 CSV** ：支持指定工作表/A1范围/取值模式，输出至 stdout 或原子落盘；数据被截断时默认中止，需 `--allow-truncated` 才接受不完整结果。

  - 示例：`dws sheet export-csv --node NODE_ID --sheet-id SHEET_ID --range A1:Z1000 --value-render-option raw_value --output ./data.csv`
- **样式与公式操作更完整** ：支持行列像素/尺寸/行高自适应、公式替换、斜体/下划线/删除线/字体族/四边边框；批量样式可在一次原子请求中处理多个区域。

  - 相关参数：`--size-type pixel|standard|auto`、`--match-formula`、`--font-style`、`--font-line`、`--font-family`、`--border-styles-json`

#### IM 与机器人消息能力增强

- **机器人支持图片 URL 与本地文件消息** ：`send-by-bot` 按消息类型发送公网图片或上传本地文件，未指定类型默认发送 Markdown。

  - 图片：`dws chat message send-by-bot --robot-code ROBOT_CODE --group CID --msg-type image --image-url https://example.com/image.png`
  - 文件：`dws chat message send-by-bot --robot-code ROBOT_CODE --group CID --msg-type file --file-path ./report.pdf`
- **会话快捷栏管理** ：支持快捷栏查询/添加/隐藏/排序及自定义入口管理。

  > **[!NOTE]**
  >
  > 删除自定义入口需显式确认。

  - 相关命令：`dws chat toolbar list|add|hide|sort|create-custom|update-custom|remove-custom`
- **流式卡片支持 @成员与 @所有人** ：群卡片支持传入 `--at-open-dingtalk-ids` 或 `--at-all`。

  - 示例：`dws chat message send-card --group CID --at-all`
  - 提示：原生 `send-card` 仅创建卡片，需用 `update-card --flow-status 3` 完成；自动创建+更新请用 `dws chat +messages-send-card`。
- **Chat 自动翻页支持结果上限与请求间隔** ：核心消息/会话/群组/收藏列表 Shortcut 支持 `--page-all` 下的 `--max-items` 与可取消的  `--page-delay`，返回续页及截断信息。

  - 示例：`dws chat +chat-messages --group CID --page-all --max-items 300 --page-delay 0`
- **更多 Chat 命令可被 Agent 直接发现** ：30 个 typed Chat 命令已进入 Runtime Schema 与 Agent 目录，敏感写操作含确认要求。

  - 入口：`dws schema chat --compact`

#### 审批事件能力增强

- **审批事件能力增强** ：支持审批任务创建/完成/转交及实例发起/终止/完成事件，输出类型化结果。

  - 查看事件：`dws event list --category oa --format json`
  - 示例：`dws event consume user_oa_approval_task_created user_oa_approval_instance_finished --flatten`

#### 文档与文件协作增强

- **钉盘普通预览文件支持评论** ：支持查询/创建全文纯文本评论。

  > **[!NOTE]**
  >
  > 仅适用于普通预览文件，与钉钉文档评论入口独立。

  - 相关命令：`dws drive comment list`、`dws drive comment create`
- **导出与下载提供稳定机器回执** ：JSON 模式下，文档导出/文件下载/历史版本下载的进度写入 stderr，成功时 stdout 仅输出含路径与字节数的 JSON。

  - 相关命令：`dws doc export`、`dws drive download`、`dws drive download --version`

### **体验优化**

#### Skill 布局与调用成功率

- **默认 Skill 布局由 mono 切换为 multi** ：新装/`dws skill setup`/`dws upgrade` 默认启用按产品拆分的 Skill，mono 安装升级时自动迁移，调用成功率提升约 25%；旧布局任可显式选择 legacy mono。

  - 多 Skill：`dws skill setup --mode multi --target codex`
  - 旧布局：`dws skill setup --mode mono --target codex`

#### Chat、文档与 Agent 交互

- **Chat 读取结果统一** ：typed 命令与 Shortcut 统一提供顶层 `messages`，稳定输出 `messageId` 与 `text`，保留原有响应字段。
- **发送后 ID 链路更清晰** ：发送结果中的 `openTaskId` 用于 `query-send-status`，查询得 `openMessageId` 和 `openConversationId` 用于编辑/撤回。

  > **[!NOTE]**
  >
  > 勿将任务 ID 当作消息 ID。

  - 流程：`send → query-send-status → edit/recall`
- **钉钉文档导入增加原文件兜底** ：html/pdf/zip/无扩展名等非白名单文件不报错而上传原文件。

  > **[!NOTE]**
  >
  > 调用方可通过 `fallback: "upload"` 和 `converted: false` 判断结果。
- **IM 自然目标与历史读取对齐** ：Chat Shortcut 执行前唯一解析人员/群聊，历史查询涵盖时间范围/排序/全量翻页/续页账本/安全导出和话题回复分页。
- **Wiki 动态输出更简洁** ：`wiki feed list` 统一时间格式、裁剪冗余字段；

  > **[!NOTE]**
  >
  > `--limit` 默认 10、最大 20。
- **Agent 可透传版本与扩展上下文** ：普通非插件 MCP 请求支持校验后的 `DWS_AGENT_VER` 和敏感 JSON 对象 `DWS_AGENT_EXT`；两者不发往 A2A/OAuth/Discovery或第三方插件。

#### 兼容性说明（ **行为变更** ）

- **在线电子表格 CSV 公式语义显式化**：`dws sheet csv-put` 中 `=` 开头字段作为公式写入；

  > **[!NOTE]**
  >
  > 字面量文本请在字段前加单引号。
- **行列长度改为严格正整数校验** ：`sheet insert-dimension`/`delete-dimension`/`update-dimension` 拒绝 `2x`/`3foo` 等畸形值当作数字执行；

  > **[!NOTE]**
  >
  > 脚本参数须为完整正整数。
- **批量样式改为原子提交** ：`sheet range batch-set-style` 整批原子回滚，上限 100 区域/20万单元格，`--ranges` 须为 JSON 数组且各区域带工作表前缀。
- **CSV 导出使用独立命令**：`dws sheet export` 仅导出 xlsx；CSV 请改用 `dws sheet export-csv`，勿传无效参数 `--export-format csv`。
- **AI 听记权限参数类型更准确**：`dws minutes permission apply --policy` 在 Help/Schema 中类型由字符串改为整数，合法值仍为 `2`/`3`/`4`。

### **问题优化**

- **IM 翻页不再把不完整结果当成功** ：消息/话题回复/@我的消息/我的群等 Shortcut 保留部分失败，拒绝缺失/停滞游标，跨页去重。

  - 相关命令：`dws chat +chat-messages`、`dws chat +search-msg`、`dws chat +thread-replies`、`dws chat +at-me`
- **IM 搜索与流式卡片写入更安全** ：会话目标不可核验时中止搜索；卡片更新需业务成功凭证，不以传输成功为据。
- **流式卡片避免重复更新** ：服务端返回 `success: true` 视为有效写入回执，仍拒绝显式失败/冲突/`bizId` 漂移。
- **在线电子表格公式校验恢复可用** ：`dws sheet formula-verify` 调用正确远端工具，修复网关工具名不匹配导致的失败。
- **个人事件正确继承根级 Token** ：`event consume`/`status`/`stop`/`+listen-im` 继承根级 `--token`；凭证经 owner-only 内存态 IPC 传递，不落盘至参数/环境/配置/日志/状态文件。
- **文档 Shortcut 写入结果更可靠** ：写入/回读/分页/模板版本/导出/媒体/本地文件流程拒绝模糊成功结果，降低 Agent 误判风险。
- **文本输入限制一致** ：字面量/stdin/`@file` 统一字节上限，文件打开后仍限读，防止路径替换/文件增长绕过限制。
- **Agent 路径与参数恢复失败时停止** ：CLI 命令/参数无法对齐时中止猜测重试，降低错误写操作风险。

## **2026-08-07**

### **更新说明**

本周CLI 聚焦 **钉钉文档与知识库、日历邮件与 AI 听记、IM 与 OA 协作、Agent 与 Schema 体验** 四大方向，共发布 [v1.0.56](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.56) / [v1.0.57](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases/tag/v1.0.57) 两个稳定版及多个 beta 版本。

### **新增功能**

#### 钉钉文档与知识库

- **钉钉文档快捷操作** ：支持安全下载、内容历史查看、审阅、媒体处理、样式调整和访问共享等工作流。

  > **[!NOTE]**
  >
  > 涉及修改或授权时仍需先确认。

  - 相关命令：`dws doc +fetch`、`dws doc +export`、`dws doc +history-list`、`dws doc +review`、`dws doc +media-download`、`dws doc +background-update`、`dws doc +access-grant`
- **文档内嵌白板工作流** ：支持插入、读取和更新白板内容，可上传 Vector/SVG 资源。

  > **[!NOTE]**
  >
  > 插入和更新写入前需确认。

  - 相关命令：`dws doc whiteboard insert`、`dws whiteboard query`、`dws whiteboard update`、`dws doc media upload`
- **知识库动态查询** ：按游标分页查询文档更新、上传与评论动态，可排除指定文件。

  - 相关命令：`dws wiki feed list`
- **AI 表格工作流编辑参考** ：获取服务端工作流编辑说明与 `workflow-dsl/v1` 示例。

  - 相关命令：`dws aitable workflow edit-example`

#### **日历、邮件与听记**

- **循环日程实例查询** ：按事件 ID、时间范围和游标查询具体实例。

  - 相关命令：`dws calendar event instances`
- **企业邮箱日历与邮件工作流** ：查询邮箱日历及日程、导出邮件为本地文件、分享邮件到单聊。

  - 相关命令：`dws mail calendar list`、`dws mail calendar-event list`、`dws mail message export`、`dws mail message share-to-chat`
- **AI 听记补齐能力** ：删除个人热词、为用户申请指定级别听记权限、按时间或游标查询语音备忘列表。

  - 相关命令：`dws minutes hot-word delete`、`dws minutes permission apply`、`dws minutes audio-memo list`

#### **云盘能力**

- **支持筛选最近修改文件及 Markdown 版本对比** ：比较远端版本或本地文件的差异。

  - 相关命令：`dws drive list --latest 5`、`dws markdown diff --node <nodeId> --version 3 --version2 5`
- **大文件下载支持分片与断点续传** ：并行下载、校验文件指纹、401/403 后刷新凭据、`Ctrl+C`中断时保留检查点。

  - 相关命令：`dws drive download`、`dws drive download-version`
  - 新增参数：`--part-size`、`--parallel`、`--no-resume`

#### **IM 与 OA 协作**

- **IM Agent 工作流覆盖更完整** ：统一发送、流式卡片、消息搜索、话题回复与资源下载等 Shortcut 可被稳定发现，群与稳定 ID 解析、分页及 JSON 导出链路补齐。

  - 相关命令：`dws chat +messages-send`、`dws chat +messages-send-card`、`dws chat +search-msg`、`dws chat +thread-replies`、`dws chat +messages-resource-download`
- **聊天回复支持 @成员和 @所有人** ：可直接传入成员 `openDingTalkId`列表或群聊@所有人。

  - 新增参数：`--at-open-dingtalk-ids`、`--at-all`
  - 相关命令：`dws chat message reply`
- **新增联系人个人状态更新** ：更新个人状态文本，用于同步办公地点或当前状态等信息。

  > **[!NOTE]**
  >
  > 写入前需确认。

  - 相关命令：`dws contact user update-ownness`
- **新增 OA 审批发起前置工作流** ：查询表单 Schema、预测审批路径，确认后创建审批实例。

  > **[!NOTE]**
  >
  > 既可使用简单参数，也可提交完整请求体。

  - 相关命令：`dws oa approval form-schema`、`dws oa approval forecast-process`、`dws oa approval create-instance`

### **体验优化**

#### **Agent Skill 与 Schema**

- **命令契约统一** ：原生命令与 Shortcut 统一声明参数、约束、确认规则、Help 和 Runtime Schema，Agent 看到的契约与实际执行一致。

  - 相关命令：`dws schema --compact`
- **Schema 上下文更可控** ：compact 结果聚焦可执行契约，避免加载不必要元数据。

  - 示例：`dws schema --cli-path "chat message reply" --compact`
- **Chat Skill 上下文减负** ：常见激活路径的上下文占用下降约 35%，能力覆盖保持不变。

  - 相关命令：`dws schema --cli-path "chat message send" --compact`
- **多 Skill 路由更清晰** ：长尾能力归入`dingtalk-misc`，共享能力由`dingtalk-shared`提供，减少 Agent 在相近 Skill 之间的选择歧义。

  > **[!NOTE]**
  >
  > **建议** ：Skill 集成按新包名引用共享与长尾能力。

#### **Agent 身份与参数**

- **Agent Product 与 Host 身份分离** ：新集成使用`DWS_AGENT_PRODUCT`表示产品、`DWS_AGENT_HOST=cloud|desktop`表示运行形态。

  > **[!NOTE]**
  >
  > 仅用于可观测性和消息展示，不改变 PAT、认证或路由。
- **参数别名更安全** ：CLI请求前拒绝含糊、被拦截或冲突的别名，正确处理`--dry-run false`显式布尔值。
- **必选组合判断更准确** ：空字符串不再满足 `at_least_one` / `exactly_one` 约束，调用方至少为一个成员传入非空值。

#### 兼容性说明（ **行为变更** ）

- **Recovery 工作流退役** ：`dws recovery plan/execute/finalize`不再支持，改用`dws doctor`、`dws schema`和业务命令排查重试。
- **动态发现缓存退役** ：`dws cache refresh/status/clean` 仅保留历史参数兼容入口，不刷新端点，通过`dws upgrade`获取最新静态端点、用`dws schema` 检查当前命令契约。
- **旧 Chat 命令进入迁移模式** ：`dws chat send/history`及`dws im`别名给出迁移提示，新调用使用`dws chat message send/list`。
- **Agent Host 历史组合值兼容** ：`qwenwork_cloud`等标签仍可使用，新集成请分别设置`DWS_AGENT_PRODUCT`与`DWS_AGENT_HOST`。

### **问题优化**

- **Chat 媒体下载 JSON 恢复可解析** ：返回干净的`success`、`downloadUrl`和`output`字段，不再被进度信息污染。

  - 相关命令：`dws chat message download-media --format json`
- **IM 消息与资源处理更可靠** ：精确解析接收人，保留富文本和嵌套资源，同名下载不再相互覆盖，非交互读取不静默返回空结果。

  - 相关命令：`dws chat +chat-messages`、`dws chat +messages-send`
- **个人事件订阅避免无界重试** ：确定性失败遵循退避策略、`Retry-After`与终止状态，不再形成持续回调风暴。

  - 相关命令：`dws event consume`
- **共享文件系统事件消费恢复稳定** ：当`~/.dws`位于NFS/CSI/FUSE文件系统时，事件总线会使用经过权限校验的用户私有运行目录，避免 `bind: errno 524`。

  > **[!NOTE]**
  >
  > **建议** ：多用户部署提供私有`XDG_RUNTIME_DIR`。

  - 相关命令：`dws event consume`
- **Shortcut 确认结果更明确** ：在stdin关闭、用户拒绝或取消时返回明确的非零错误，不再表现为"成功但未执行"。

  > **[!NOTE]**
  >
  > **建议** ：自动化调用先完成用户确认，预览使用`--dry-run`。
- **邮件分享到聊天的确认门禁补齐** ：首次远程写入前必须显示确认，确认后的自动重试仍可继续，降低误分享风险。

  - 相关命令：`dws mail message share-to-chat`

## **2026-07-31**

### **更新说明**

本周发布 v1.0.55 稳定版：

- 人事大脑（HR Brain）产品上线；
- 约 30 个云盘/文档/在线表格/群聊命令补齐；
- 全部 210 个内置快捷命令以完整 Agent 契约发布；
- 旧版 `chat media upload` 正式退役；
- 个人事件订阅再扩 8 类事件。

```
# 人员搜索
dws hrbrain search employees --keyword "张"

# 发送本地文件到群聊（推荐路径）
dws chat message send --group <openConversationId> --title 文件 --msg-type file --file-path ./report.pdf
```

### **新增功能**

#### **人事大脑（HR Brain）产品上线** {#h4-HR-Brain}

- **人才与组织洞察命令族** ：人才库浏览（列表/详情/成员）、员工画像（元数据/查询/标签/履历/绩效）、基础与规则化人员搜索，共 11 个命令。

  - 相关命令：`dws hrbrain talent-pool list/detail/employees`、`dws hrbrain profile metadata/query/labels/career/performance`、`dws hrbrain search employees/employees-structured/fields`

#### **工作空间命令面扩充** {#h5-}

- **约 30 个命令补齐** ：钉钉云盘版本与权限操作、钉钉文档样式、在线表格评论/版本/公式校验、群聊文本表情就地更新等，命令统一携带安全与确认元数据。
- **云盘覆盖上传** ：`dws drive upload --node <fileId>` 可替换已有文件（与 `--folder` 互斥，支持 dry-run）。

  > **[!NOTE]**
  >
  > 写入前需确认。
- **文档分片读取与群提及** ：`dws doc read --content-format jsonml` 支持按大纲/范围/区块/自定义标签读取片段；文档评论创建、回复、更新支持通过 `--mentioned-open-conversation-id` @ 群。
- **群昵称清除与跨组织待办** ：`dws chat group update-nick` 省略 `--nick` 即清除群昵称；`dws todo task list --query-all` 跨组织查询待办。

#### **快捷命令与事件订阅扩展**

- **210 个快捷命令完整契约发布** ：全部内置 `+快捷命令`（含 88 个群聊快捷命令）以审阅过的 Runtime Schema 叶子工具发布，含可执行路径、参数约束、选择指引与 dry-run 能力；`dws shortcut list` 仍是轻量批量发现入口。
- **个人事件订阅扩容** ：新增 8 类 IM 事件键；一次 `dws event consume` 可订阅消费多个事件键；停止订阅时精准关闭对应本地消费者，其他消费者不受影响。
- **MCP 地址解析** ：`dws mcp url get <mcpId>` 将 MCP 市场 ID 解析为当前用户与组织维度的 Streamable HTTP 地址。

#### **Agent 集成身份**

- **Agent 身份标签** ：新增 `DWS_AGENT_HOST`（运行形态）与 `DWS_AGENT_PRODUCT`（产品归属）环境变量，用于日志与统计归因；仅声明性用途，不参与认证与路由。

### **体验优化**

#### **其他体验优化**

- **多账号安全规则强化** ：组织内多账号且无唯一默认账号时，Agent 必须显式询问，不得猜测或使用最近登录账号。
- **Skill 指引渐进化** ：内置产品指引重组为渐进式发现结构，降低上下文占用。
- **旧版登录态平滑迁移** ：v1.0.53 之前的全局/组织级登录状态自动迁入身份化令牌存储，外部联系人等无目录身份也能正常登录，不跨账号借用令牌。

#### **兼容性说明（行为变更）**

- `chat media upload` **退役** ：基于 AppKey/AppSecret 的旧版媒体上传命令已从命令目录、帮助与 Skill 中移除，历史调用会收到明确的迁移提示；本地文件请改用 `dws chat message send --msg-type file --file-path <路径>`，已持有 mediaId 的调用方可继续用 `--msg-type image --media-id`。

### **问题优化**

- **快捷命令不再"静默返回空"** ：通讯录、审批、知识库、云盘、AI 听记、日历、考勤、群聊、日志等读类快捷命令修复了后端有数据却被投影为空结果的问题。
- **消息读取渲染增强** ：消息列表快捷命令可正确渲染卡片与自动回复富文本、展开合并转发记录、将不可解密的加密消息标记为 `[加密消息]`；`dws chat message download-media` 新增 `--msg-id` / `--open-message-id` 别名。
- **命令契约边界修复** ：审批撤回与文档版本回滚在确认/预检前先遵守 `--dry-run`；云盘重命名避免扩展名重复、文档重命名保留原显示名；云盘详情恢复 `fileSize` 等专属字段；待办提醒规则非法 JSON 会被拒绝。
- **外部联系人兼容** ：仅暴露 openDingTalkId 的外部/跨组织联系人可被正常解析与保留。

## **2026-07-24**

### **更新说明**

本周是能力与渠道双爆发， **企业创建与员工邀请命令上线、366 个** `+快捷命令` **落地、同一组织多账号登录、个人 IM 事件订阅扩展到已读回执/撤回/表情回应，并上线官方多平台 Homebrew 渠道** 。

> **[!NOTE]**
>
> 建议通过 `dws upgrade` 或 Homebrew 升级，并关注事件输出相关的兼容性说明。

```
# 或通过 Homebrew 安装
brew install dingtalk-workspace-cli

# 体验快捷命令
dws sheet import create --file ./data.xlsx
```

### **新增功能**

#### **企业开通与办公命令覆盖**

- **企业创建与成员邀请** ：新增创建钉钉企业、按手机号邀请员工、开通企业登录账号命令。

  - 相关命令：`dws contact org create`, `dws contact user invite`, `dws contact account create`
- **366 个声明式快捷命令** ：覆盖 16 个服务的 `dws <服务> +<命令>` 快捷入口，含单命令封装与多步智能工作流，具备命名参数、校验与确认元数据、写操作 dry-run 保护。

  - 示例：`dws aitable +import-upload`
- **在线表格导入** ：本地 xlsx/xls 一键转换为在线表格并轮询导入进度。

  - 相关命令：`dws sheet import`, `dws sheet import create`, `dws sheet import get`
- **AI 表格工作流写入** ：支持应用校验过的 workflow-dsl 定义。

  - 相关命令：`dws aitable workflow create/update`

#### **同一组织多账号**

- **一个组织内登录多个账号** ：profile 按"组织：用户"区分，`--profile` 可用组织名/ID + 用户名/ID 精确选择；`dws auth logout --profile` 支持登出单个账号或整个组织的所有账号，互不覆盖凭证。

#### **个人 IM 事件订阅扩展**

- **更多事件类型** ：新增单聊与群聊的消息已读回执、撤回、表情回应事件；支持按 staffId 或 openDingTalkId 订阅指定发送人的消息。

#### **官方 Homebrew 渠道**

- **多平台 Homebrew 安装** ：官方提供 stable 与 beta 两个 Formula，覆盖 macOS/Linux 的 Intel 与 Apple Silicon/ARM64；beta 为 keg-only，不会覆盖 stable。

  - 示例：`brew install dingtalk-workspace-cli`

### **体验优化**

#### **其他体验优化**

- **认证与凭证可靠性增强** ：组织策略拒绝会在任何变更前立即终止；长时间运行的客户端一致地重载与刷新访问令牌；并发凭证写入原子化。
- **命令本地校验** ：无效的在线表格/任务目标在本地即失败；AI 表格导入上传强制携带有效文件大小。

#### **兼容性说明（行为变更）**

- `event consume` **输出默认保持传输信封** ：`ndjson` / `json` / `pretty` 输出默认保留 `type/event_type/data/headers` 信封结构（`compact` 处理器维持原状）；Agent 工作流如需直接读取事件专属顶层字段，请使用 `--flatten`（与 `-f raw`, `--debug-raw-events` 互斥），`dws event schema --flatten` 可查看对应结构。
- **Windows 便携凭证包不再假装支持** ：`dws auth export` / `dws auth import` 在 Windows DPAPI 注册表凭证场景会提前明确报错，不再读写凭证与文件。

### **问题优化**

- **Schema 路径兼容性修复** ：面向用户的 Schema 查询重新支持空格、点号、斜杠分隔的 CLI 路径写法。
- **插件命令树注册恢复** ：已安装插件重新注册其 manifest 声明的命令树（HTTP 与 stdio），插件可替换隐藏的兼容回退命令（如 `conference`）而不再被当作分发冲突跳过。
- **IM 快捷命令对齐** ：IM 发送快捷命令默认携带与 `chat message send` 一致的 AI 发送标记（可用 `--ai-tag=false` 关闭），并保留搜索、会话 ID、分页大小等兼容别名。
- **发布渠道版本校验修复** ：npm，Homebrew 与打包二进制的版本标记校验不再因相邻字节粘连而误拒正确的稳定版二进制。

## **2026-07-17**

### **更新说明**

本周发布 v1.0.52 稳定版，带来三大能力：

- **个人事件订阅** （实时监听 @ 我与指定会话消息）、 **本地操作审计日志** 、 **22个产品和564个工具的稳定 Agent 命令目录** ；
- 同时补齐在线表格、群聊、云盘、文档多项命令。

```
# 监听个人事件
dws event consume

# 查看近期操作审计
dws audit tail
```

### **新增功能**

#### **个人事件订阅**

- **实时监听个人 IM 事件** ：新增 `dws event` 命令族，可订阅"@ 我的消息"、指定单聊与指定群聊的消息事件；多个本地消费者共享一条事件总线、输出互不干扰。

  - 相关命令：`dws event list`, `dws event schema`, `dws event consume`, `dws event status`, `dws event stop`
  - 示例：`dws event consume`

#### **本地操作审计**

- **用户操作审计日志** ：通过 `dws` 执行的操作会生成脱敏的每日 JSONL 记录（操作者、命令、结果类别、耗时等），并以哈希链防篡改；支持查看、导出与校验。

  - 相关命令：`dws audit tail`, `dws audit export`, `dws audit verify`

#### **命令能力补齐**

- **在线表格** ：新增数据表、透视表、网格线相关命令。
- **群聊** ：新增消息收藏能力。
- **钉钉云盘** ：新增容量统计与快捷方式命令。
- **钉钉文档** ：评论支持更新与删除（`dws doc comment update/delete`）

#### **Agent 命令目录**

- **稳定命令目录上线** ：`dws schema` 提供确定性的 22 产品 / 564 工具目录，构建期嵌入、无需运行时发现，支持按产品/命令组/叶子命令渐进查询，含完整参数契约与安全确认元数据。

  - 示例：`dws schema chat`

#### **macOS 凭证迁移**

- **钥匙串到文件加密的安全迁移** ：`dws auth migrate-keychain --to file-dek` 支持沙箱与普通进程共享登录态，迁移前逐项预检、支持 `--dry-run` 预览、需显式 `--yes` 确认。

### **体验优化**

- `event consume` **更适配自动化编排** ：输出固定的就绪行与退出摘要，支持 stdin EOF 优雅退出，`--profile` 正确传递，订阅按归属清理，编排方无需 sleep 或担心订阅泄漏。
- **IM 阅读体验对齐** ：`chat message list` 保留引用、合并转发与图片上下文；消息搜索权限受限时展示服务端友好提示；`ding message list` 同时展示 DING 内容与状态。
- **macOS 发布包签名升级** ：官方 macOS 压缩包现要求 Apple Developer ID 签名 + 时间戳 + 强化运行时，签名校验不通过即拒绝发布。

### **问题优化**

- **智能分类建群修复** ：`dws chat category create-smart` 的分类名、群名关键词、成员 ID 正确映射到服务端契约，空值本地拦截，网络连接失败给出可操作的诊断信息。
- **桥接守护重启稳定性** ：修复重启竞态与进程组管理，不再出现重启循环或残留进程。
- **复杂消息与附件完整送达** ：富文本图片按序保留、排队回合附件不丢失、未知消息类型透传原始 JSON；嵌套聊天记录中的图片/音频/视频/文件可恢复下载。
- **macOS 钥匙串模式变更兼容** ：凭证读取不再误创建密钥，密钥不匹配会明确报告而非当作未登录。

## **2026-07-10**

### **更新说明**

本周亮点：

- 目标管理（Agoal）产品上线；
- 机器人桥接（dev connect）获得完整的守护与健康监控能力；
- 运行时切换为静态端点、不再依赖动态服务发现（命令面保持兼容）；
- 全局 `--jq` / `--fields` 过滤在产品命令上全面生效。

> **[!NOTE]**
>
> 建议通过 `dws upgrade` 升级，并关注兼容性说明。

```
# 查看所有机器人桥接连接状态
dws dev connect list

# 产品命令使用 jq 过滤
dws contact user search --query 张 --jq '.result'
```

### **新增功能**

#### **目标管理（Agoal）产品上线**

- **Agoal 命令族落地** ：覆盖战略、合约、记分卡、用户目标、报告与目标模板六大命令组，并附带配套 Skill。

  - 相关命令：`dws agoal ...`

#### **机器人桥接守护与监控**

- **连接监控四件套** ：`dws dev connect list`（状态总览表）、`dws dev connect status`（心跳/会话详情，支持 `--json` 对接外部监控）、`dws dev connect restart`, `dws dev connect stop`。
- **自动拉起与通知** ：`--alwayson` 崩溃自动重启；`--notify-staff-id` 在启动/停止/崩溃时向指定成员发送钉钉通知。
- **凭证免落盘** ：`--unified-app-id` 启动时自动获取 clientId/clientSecret，密钥不再出现在命令行与状态文件中。
- **API 发送的文件可下载** ：通过 `dws chat message send --msg-type file` 发送的文件，机器人侧现在也能下载到本地，文件问答场景全链路打通。

#### **命令能力补齐**

- **群聊能力补齐** ：新增群公告 `chat group notice create/edit/get/list`、群分享邀请、文本翻译、智能分类建组、消息表情回复列表。
- **钉钉文档导入** ：`dws doc import` 发起导入，`dws doc import get` 查询导入任务。
- **邮箱能力补齐** ：邮箱资料、批量获取邮件、撤回与撤回详情、自动回复设置、黑白名单管理。
- **在线表格行列分组** ：`dws sheet group-dimension` / `ungroup-dimension` 支持整行/整列分组与取消分组。
- **机器人消息 @ 指定成员** ：`dws chat message send-by-bot` 新增 `--at-open-dingtalk-ids`，可按 openDingTalkId @ 机器人或跨组织用户。
- **钥匙串健康诊断** ：`dws doctor` 新增钥匙串检查；`dws auth status` 可区分"未登录"与钥匙串不可用/密钥缺失，并给出修复提示。

### **体验优化**

#### **其他体验优化**

- 全局输出过滤全面生效：`--jq` / `--fields` 此前在产品命令上被忽略，现在所有产品命令与 `dws api` 行为一致。

  - 示例：`dws minutes list mine --jq '.[0].title'`
- `dws skill setup --dry-run` 纯预览：只打印将要写入的内容，不再触碰 Skill 目录与配置。
- 批量样式更新可追踪：`dws sheet range batch-set-style` 在 JSON 模式下逐行报告结果（`{index, sheetId, range, ok, error}`），配合 `--continue-on-error` 可精确定位部分失败。

#### **兼容性说明（行为变更）**

- 运行时不再依赖动态服务发现：开源版切换为静态端点运行时，启动更快更稳定；既有命令与兼容别名保持不变。此前"命令目录缓存"类问题的影响面进一步收窄。
- `dws pat chmod` 默认授予长期权限：不带 `--grant-type` 时默认申请 `permanent` 授权（原为会话级）；会话级授权请显式传 `--grant-type session --session-id <id>`。
- `chat file upload` 入口下线：该隐藏入口现返回明确的下线提示；上传文件请改用 `dws chat message send --msg-type file --file-path <路径>`。
- 通讯录标签（label）为正式能力：`dws contact label list/get/list-members` 恢复为真实能力；`contact role` 保留为别名。

### **问题优化**

- **机器人互 @ 端到端修复** ：机器人 @ 另一个机器人的发送与接收链路修复，@ 标记在所有场景正确渲染。
- **真机 QA 批量修复** ：AI 表格图表/仪表盘分享开关（`--enabled false` 可关闭）、会话信息查询别名、通讯录 `--dept` 参数拼写、知识库节点类型枚举修正、DING 消息列表默认类型等十余处命令行为修正。
- **日历 dry-run 不再真实调用** ：`dws calendar event list --dry-run` 现在只打印预览。
- **凭证读取无副作用** ：钥匙串读取路径不再生成或替换密钥，缺密钥/钥匙串不可用会以明确诊断错误呈现。
- **桥接回合调度非阻塞** ：回合进行中收到的新消息合并为一条待处理跟进，不同会话可并行推进；Gemini 通道改走官方 generateContent API，无需本地可执行文件。

## **2026-07-03**

### **更新说明**

本周重磅：

- **多组织登录上线** ，一台设备可同时登录多个钉钉组织并随时切换，命令支持 `--profile` 一次性指定目标组织；
- **在线表格与日志** （report）的结构化输入能力对齐；
- **AI 发送徽标** 默认开启。

```
# 登录第二个组织
dws auth login

# 查看与切换组织
dws profile list
dws profile switch <corpId>
```

### **新增功能**

#### **多组织登录与 Profile 管理**

- **同时登录多个钉钉组织** ：对新组织执行 `dws auth login` 即新增一个 profile；凭证按组织隔离存储在系统钥匙串。
- **组织切换与查询** ：`dws profile list` 查看已登录组织（含主组织/当前标记与有效性），`dws profile switch <名称|corpId|->` 持久切换（`-` 切回上一个，无参数时打开交互选择器）

  - 示例：`dws profile switch corpA`
- **单条命令指定组织** ：全局参数 `--profile <名称|corpId>` 让单条命令在指定组织上执行，不改变默认组织。

  - 示例：`dws contact user search --query 张 --profile corpB`
- **新旧版本双向兼容** ：旧版单组织令牌自动迁移并在需要时镜像回原存储位，旧版二进制与嵌入式宿主不受影响。

#### **结构化输入增强**

- **日志提交支持文件输入** ：`dws report entry submit` 原生支持 `--contents-file <path>` 与 `--contents -`（stdin），长内容不再受 shell 引号困扰。
- **JSON 类参数支持** `@file` **/** `@-`：`--values`, `--criteria`, `--sort-keys` 等结构化 JSON 参数可直接从文件或管道读取。

  - 示例：`dws sheet range update --values @cells.json`
- **在线表格超链接写入** ：`dws sheet range update` 新增 `--hyperlinks` 参数，按二维网格为单元格写入超链接。

### **体验优化**

#### **其他体验优化**

- **在线表格读写格式更宽容** ：`range update` 接受标量单元格（字符串/数字/布尔自动包装）与 `null` 清空单元格；`range read` 在富 `cells` 结构外同时输出扁平 `values` 二维数组，便于脚本处理。
- **帮助只展示可调用命令** ：后端未部署的"幻影"命令不再出现在 `--help` 中，空命令组自动折叠。
- **日志 Skill 对齐新命令** ：Skill 文档统一引导使用 `entry submit` / `inbox list` / `outbox list` 资源.动词式命令；旧别名仍可执行，会提示已废弃。
- **多组织 Skill 支持** ：新增多组织使用规则与决策树说明，读/搜索类场景可跨组织编排。

#### **兼容性说明（行为变更）**

- `--ai-tag` **默认开启** ：通过 `dws chat message send` / `reply` 发送的消息默认携带钉钉「通过AI发送」徽标；如需以纯用户身份发送，请显式传 `--ai-tag=false`。
- **不会静默跨组织取令牌** ：当前组织凭证读取失败时不再回退到其他组织的令牌，而是明确报错，避免误操作到错误组织。

### **问题优化**

- **PAT 授权 agentCode 传递修复** ：显式声明的 `DINGTALK_DWS_AGENTCODE` 现在原样传递到授权与后续命令检查，授权与实际调用不再分裂到不同 Agent 身份；`dws pat chmod --agentCode` 仍是最高优先级。
- **多组织凭证并发安全** ：`profiles.json` 读写加锁并原子写入，损坏时自动隔离重建；钥匙串瞬时读取失败不再误清已有登录状态。

## **2026-06-26**

### **更新说明**

本周是命令能力与安装体验双升级：

- **通讯与结构化办公两大域命令树全面扩充** （日历、AI 听记、邮箱、群聊文件、待办附件、AI 表格高级能力等）；
- **国内安装镜像开箱即用** （Gitee 自动回退）；
- **机器人桥接本地 AI** 支持任意命令行工具接入。

```
# 查询主日历
dws calendar book get --id primary

# 上传文件到群聊
dws chat file upload --group <openConversationId> --file ./slides.pdf
```

### **新增功能**

#### **日历、AI 听记、邮箱命令扩充**

- **日历查询与权限** ：新增日历查询（支持 `--id primary` 主日历）、按名称模糊搜索日历、日历访问控制列表查询；新增 `attendee list/add/delete` 参与人管理；事件/参与人/会议室/附件命令支持 `--calendar-id` 指定非主日历。

  - 相关命令：`dws calendar book get/search`, `dws calendar acl list`, `dws calendar attendee list/add/delete`
- **AI 听记标签管理** ：新增标签列表与按标签查询听记；听记列表命令统一为 `dws minutes list mine/shared/all`。

  - 相关命令：`dws minutes tag list`, `dws minutes tag query --tag-id xxx`
- **邮箱管理能力补齐** ：新增文件夹创建/更新/删除、邮件模板 CRUD、邮件联系人 CRUD 与批量删除、按文件夹列出邮件。

  - 相关命令：`dws mail folder create/update/delete`, `dws mail template create/list/get/update/delete`, `dws mail contact create/list/update/batch-delete`, `dws mail message list`

#### **群聊文件、待办附件与 AI 表格高级能力**

- **群聊文件上传** ：`dws chat file upload` 支持上传本地文件或远程 URL 到会话文件空间。
- **待办添加附件** ：`dws todo task add-attachment` 为待办附加本地文件。
- **AI 表格能力扩展** ：高级权限与角色、视图子命令（锁定/复制/冻结列/行高/填色规则/卡片/时间条）、分组节点管理、工作流开关、记录 upsert / 分享链接 / 历史记录、字段搜索选项等。

  - 相关命令：`dws aitable record upsert`, `dws aitable record share-url`, `dws aitable record history-list` 等

#### **安装与分发**

- **国内安装开箱即用** ：安装脚本自动探测 GitHub 可达性，不可达时自动切换到 Gitee 镜像下载全部资源，国内环境直接 `curl ... | sh` 即可；也可通过 npmmirror 的 npm 渠道安装。
- **Skill 内置于二进制** ：`dws skill setup` 默认使用内置 Skill 副本，离线也能安装/刷新 Skill。

#### **机器人桥接本地 AI**

- **任意 AI CLI 工具可接入** ：`dws devapp robot connect` 新增通用 `custom` 通道，通过 `--agent-cmd "<命令>"` 桥接任何"接收问题、输出答案"的无头 AI 命令行工具，自建 Agent 无需改代码即可接入钉钉机器人。

  - 示例：`dws devapp robot connect --agent-cmd "my-agent ask"`

### **体验优化**

- **会话命令语义明确** ：机器人桥接中 `/new` 开启新会话且保留旧会话（可恢复），`/clear` 真正销毁当前会话，二者不再混同。
- **输出契约统一** ：成功结果统一携带 `success: true`，缺少必填参数的提示统一为 `missing required flag(s): --x`，dry-run 输出格式对齐。
- **参数解析增强** ：显式布尔值（如 `--flag false`）正确生效；考勤班次打卡时间支持 `HH:mm` 格式自动转换。
- **输入本地校验** ：日历重复规则、考勤排班/班次/考勤组输入在本地先行校验，错误更早暴露。

### **问题优化**

- **长对话不再被 30 秒截断** ：机器人桥接 opencode 时，长耗时回合（如数分钟的研究报告）不再因 HTTP 客户端超时被中断，回合预算由 `DWS_AGENT_TIMEOUT_MS`（默认 300 秒）控制。

## **2026-06-19**

### **更新说明**

本周重点：

- **"AI 发送"标识改为可选** ，以用户身份发送的消息默认不再带 AI 徽标，需要时通过 `--ai-tag` 显式开启；
- 同时修复在线表格导出挂起、`dws upgrade --dry-run` 误执行真实升级等问题。

```
# 发送带 AI 标识的消息（可选）
dws chat message send --group <openConversationId> --title "通知" --text "已部署" --ai-tag
```

### **新增功能**

- `ai-tag` **可选 AI 发送标识** ：`dws chat message send` / `dws chat message reply` 新增 `--ai-tag` 参数，显式传入时消息会展示"通过 AI 发送"徽标；不传则消息与人工发送一致。覆盖文本/Markdown、富媒体与单聊发送路径；机器人与 webhook 消息不受影响。

  - 示例：`dws chat message send --group xxx --title 通知 --text "已部署" --ai-tag`
- **Agent 来源识别（统计用途）** ：请求中携带 Agent 宿主类型（如 claudecode / codex / qoder / cursor 等）与实例标识，仅用于用量统计与可观测性，不参与认证与鉴权。

### **体验优化**

#### **其他体验优化**

- **文档写入自动清理非法字符** ：`dws doc create` / `dws doc update` 会自动剔除服务端拒绝的控制字符、零宽字符等（常见于复制粘贴或 AI 生成内容），不再因此写入失败；Tab 与换行保留。

#### **兼容性说明（行为变更）**

- **"AI 发送"徽标默认关闭** ：此前以用户身份发送/回复的每条消息都会带 AI 徽标；现在默认不带，需要展示时请显式使用 `--ai-tag`。依赖该徽标做来源判断的集成方请知悉。

### **问题优化**

- **在线表格导出不再挂起** ：`dws sheet export` 因状态值大小写不匹配而轮询至超时的问题已修复，导出恢复正常返回。
- `dws upgrade --dry-run` **真正只预览** ：此前该参数会执行真实升级；现在仅打印将要执行的步骤，不做任何下载与替换。
- `no-browser` **登录参数生效** ：`dws auth login --no-browser` 不再自动拉起浏览器，适用于无图形界面/远程 SSH 环境。
- **回复消息标识修正** ：开源版 `dws chat message reply` 不再错误携带内部定制版品牌的 AI 徽标。

## **2026-06-12**

### **更新说明**

本周亮点：

- 开放平台文档 RAG 搜索与错误诊断命令上线（`dws devdoc`）；
- 群聊 @ 提及渲染问题修复；并带来四层防御彻底终结"命令目录缓存中毒导致 CLI 无法启动"的问题。

> **[!NOTE]**
>
> 若你通过 npm 安装了 v1.0.36，请升级到 v1.0.37（npm 渠道对齐版本）建议通过 `dws upgrade` 升级。

```
# 诊断开放平台错误码
dws devdoc error diagnose --error-code 40078

# 读取单聊消息
dws chat message list-direct --user <userId>
```

### **新增功能**

#### **开放平台文档智能检索**

- **文档搜索升级为 RAG 检索** ：`dws devdoc article search` 接入 RAG 检索能力，返回结构化的参考结果。
- **新增错误诊断命令** ：`dws devdoc error diagnose`（别名 `troubleshoot`）用于诊断钉钉开放平台 API 错误，支持按 requestId、错误码、错误信息、API 名称等维度检索。

  - 示例：`dws devdoc error diagnose --error-code 40078`

### **体验优化**

#### **其他体验优化**

- **缓存中毒自愈机制** ：命令目录构建异常时自动隔离受损缓存并重新拉取重建，无需手动删缓存；`dws upgrade` 在替换二进制后会自动清理命令目录缓存，升级到本版本即可彻底摆脱该类故障。
- **异常降级保底** ：即使命令目录构建失败，`auth` / `cache` / `doctor` / `upgrade` 等内置命令始终可用，可自行修复。
- **PAT 批量授权更严谨** ：批量授权现在正确携带 agentCode（`--agentCode` 或 `DINGTALK_DWS_AGENTCODE`），且批量授权必须显式 `--yes` 确认后才执行，防止多 scope 授权被误触发。

#### **兼容性说明（行为变更）**

- **旧版本被缓存"锁死"的自救方法** ：v1.0.35 及更早版本若因缓存中毒无法启动，可用 `DWS_CACHE_DIR=$(mktemp -d) dws upgrade` 绕过缓存升级，或手动删除 `~/.dws/cache/<分区>/tools/` 目录，或重新执行安装脚本；

  > **[!NOTE]**
  >
  > 升级到 v1.0.36+ 后不再需要此类操作。

### **问题优化**

- **群聊 @ 提及恢复渲染** ：`dws chat message send` 发送群消息或单聊消息时，`@某人` / `@所有人` 此前因内容被 HTML 转义而显示为纯文本（接口仍返回成功）；现已保留原始 `<@...>` 标记，@ 提及可正常点击。
- **单聊消息读取命令文档对齐** ：`dws chat message list` 仅支持群聊，单聊消息读取请使用专用命令 `dws chat message list-direct`；相关文档与脚本已同步（旧用法 `list --user` 会报 unknown flag）
- **PAT 授权链接不再被转义** ：PAT 错误信息中的授权 URL 不再把 `&` 转义为 `&amp;`，复制链接直接可用。
- **文档创建不再重复标题** ：`dws doc create` 会自动去掉正文中与文档标题完全重复的一级标题，避免出现两个相同标题。

## **2026-06-05**

### **更新说明**

本周是能力大幅扩充的一周：

- **钉钉文档全命令族、知识库、AI 表格表单与导入导出** 集中落地，邮箱/待办/日志命令树完成重构对齐；
- 同时上线 **登录凭证迁移工具** （`dws auth export/import`）与 **PAT 批量授权** 。
- **请注意** ：AI 应用（aiapp）产品本周下线，PAT 授权输出格式有行为变更。

```
# 创建一篇钉钉文档
dws doc create --name "会议纪要" --content "# 结论"

# 导出登录凭证用于环境迁移
dws auth export -o dws-auth.tar.gz
```

### **新增功能**

#### **钉钉文档全命令族**

- **文档能力全面开放** ：检索（search/list/info/read）、创作（create/update）、上传下载、复制/移动/重命名，以及文件、文件夹、块级编辑与评论（list/create/reply/create-inline）；

  > **[!NOTE]**
  >
  > 创作内容支持 **DocxXML** 与 **JSONML** 两种格式并带 Schema 校验。

  - 示例：`dws doc create --name "周报" --content "# 本周进展"`

#### **知识库与 AI 表格扩展**

- **知识库管理** ：知识库空间的创建、查询、列表、搜索与成员管理。

  - 相关命令：`dws wiki space create/get/list/search`, `dws wiki member add/list/update`
- **AI 表格表单与导入导出** ：数据表表单管理；记录全量导入/导出

  > **[!NOTE]**
  >
  > 大数据量走异步任务。

  - 相关命令：`dws aitable form ...`, `dws aitable export ...`, `dws aitable import ...`

#### **凭证迁移与批量授权**

- **登录凭证便携迁移** ：`dws auth export` / `dws auth import` 打包加密凭证与配置（tar.gz，支持 `--base64` 复制粘贴），用于 Linux 沙箱等环境间迁移；`dws auth status` 表格输出新增刷新令牌有效期展示。

  - 示例：`dws auth export -o bundle.tar.gz`
- **PAT 批量授权** ：`dws pat chmod` 支持一次会话为多个产品批量授权，服务端不支持时自动回退单个授权流程。

#### **命令树重构对齐**

- **邮箱、待办、日志、群聊、通讯录命令树重构** ：对齐统一基线，日志（report）新增人类可读渲染输出。

### **体验优化**

#### **其他体验优化**

- **命令目录生成的命令原生支持别名** ：命令目录声明的别名直接注册为 CLI 别名。
- **长任务与翻页基础设施** ：异步任务与游标/分页遍历的公共能力落地，支撑导入导出、文档导出等长耗时操作。

#### **兼容性说明（行为变更）**

- `dws pat chmod` **默认输出改为摘要** ：默认打印紧凑的授权摘要（授权状态、agentCode, scope 数量、下一步提示）；解析原始 JSON 的脚本请改用 `--format json` 或 `--verbose`。
- **AI 应用（aiapp）产品下线** ：`dws aiapp create/query/modify` 已从 CLI 移除，产品数由 19 个调整为 18 个；相关脚本请移除对 aiapp 的调用。

### **问题优化**

本周无。

## **2026-05-29**

### **更新说明**

本周发布 v1.0.32 稳定版，修复两个影响面较大的问题：

- **钉钉云盘上传全面恢复** （此前几乎所有真实文件都会报 403 签名错误）与 **Apple Silicon 自升级恢复** （此前在"解压并验证"步骤被系统终止）；
- 同时 AI 表格附件一步上传命令改为公开可见。

```
# 云盘上传（已恢复正常）
dws drive upload --file ./demo.pdf

# AI 表格附件一步上传
dws aitable attachment upload-file --file ./img.png
```

### **新增功能**

- **AI 表格附件一步上传命令公开** ：`dws aitable attachment upload-file`（准备凭证 + 上传 + 提交一步完成，直接返回 fileToken）从隐藏转为公开，在 `dws aitable attachment --help` 中可见；推荐 AI Agent 默认使用该命令，而非仅完成第一步的 `attachment upload`。

  - 示例：`dws aitable attachment upload-file --base-id xxx --field-id yyy --file ./img.png`

### **体验优化**

- **根帮助附升级提示** ：`dws --help` 底部现在会提示"遇到能力缺失或命令报错。

  > **[!NOTE]**
  >
  > 请先 `dws upgrade` 升级到最新版本再试"，减少因版本过旧导致的问题排查成本。

### **问题优化**

- **钉钉云盘上传 403 修复** ：`dws drive upload` 因 Content-Type 与预签名不一致导致所有文件返回 403；现已信任服务端请求头，上传恢复正常。
- **Apple Silicon 自升级修复** ：`dws upgrade` 在 Apple Silicon Mac 上因未签名被终止的问题已修复；发布包统一附加 ad-hoc 签名,客户端可自动补签自愈。
- **附件上传文档澄清** ：`dws aitable attachment upload`（仅准备凭证）的帮助文案明确其为三步流程的第一步，并指引使用 `upload-file` 一步完成。

## **2026-05-22**

### **更新说明**

本周亮点：

- **三大新产品上线** ：AI 应用（aiapp）、钉钉直播（live）、企业人才搜索（aisearch）；
- 群聊新增消息回复命令，中文 @ 提及不再被误判为文件引用；钉钉云盘上传实现一条命令直达。新产品通过命令目录下发，执行一次 `dws cache refresh` 即可使用。

```
# 刷新命令目录（加载 aiapp/live/aisearch 等新产品）
dws cache refresh

# 一步上传文件到钉钉云盘
dws drive upload --file ./demo.pdf
```

### **新增功能**

#### **三大新产品上线**

- **AI 应用（aiapp）** ：支持按提示词创建 AI 应用、查询任务进度、基于会话继续修改。

  - 相关命令：`dws aiapp create`, `dws aiapp query`, `dws aiapp modify`
- **钉钉直播（live）** ：查询我的直播列表。

  - 相关命令：`dws live stream list`
- **企业人才搜索（aisearch）** ：按关键词 + 多维过滤搜索企业人员，维度支持姓名、部门、职位、主管、下属、手机号、工号等，可逗号分隔多选。

  - 示例：`dws aisearch person --keyword "张" --dimension name,department`

> **[!NOTE]**
>
> 以上产品需执行一次 `dws cache refresh` 加载。

#### **群聊消息回复**

- **新增** `dws chat message reply`：回复指定聊天消息，与 `send` / `send-by-bot` / `recall-by-bot` / `send-by-webhook` 并列。

#### **钉钉云盘上传一步到位**

- `dws drive upload` **一步上传** ：本地文件一条命令直达钉钉云盘，内部自动完成"获取上传凭证 → PUT 上传 → 提交入库"三步，支持 `--dry-run` 预览。

  - 示例：`dws drive upload --file ./report.pdf --folder <dentryUuid>`
- **新增云盘空间列表与文件删除** ：`dws drive list-spaces` 查看可见空间，`dws drive delete` 删除文件（需 `dws cache refresh`）
- **钉盘 URL 直接作为** `--node` **输入** ：`alidocs.dingtalk.com/document/edit?dentryKey=...` 形式的链接可整体传给 `dws doc info` / `dws doc read` 的 `--node`，无需手动拆解。

### **体验优化**

#### **其他体验优化**

- **群聊命令结构对齐服务发现** ：`chat search`, `chat group rename`、群成员管理、`chat bot search` 等命令改由命令目录动态生成，命令面与参数保持不变，后续更新下发更快。
- **多步任务失败快速返回** ：Pipeline 执行中上游返回错误码时立即报错，不再空转轮询直到超时。
- **机器人命令树完整保留** ：共享同一服务端的多个机器人命令根（消息/群组等）不再被去重合并丢失。

#### **兼容性说明（行为变更）**

- **多版本凭证隔离（安全）** ：多版本运行时凭证按版本分区存放(`app-<edition>.json`)，防止串用，开源版保持原`app.json`路径。混用多版本产生的遗留`~/.dws/app.json`可手动清理。

### **问题优化**

- **中文 @ 提及不再报错** ：机器人 webhook 消息中的 `@所有人`, `@张三` 等中文提及此前被误判为 `@文件` 语法而报"file not found"；现在仅当 `@` 后接 ASCII 路径字符时才按文件注入处理。
- `dws chat` **不再嵌套为** `dws chat chat`：多个命令目录条目贡献同一顶层命令时正确合并为单层子树。
- **尾部多余参数不再报错** ：AI Agent 在叶子命令后附带多余词语时不再报 unknown command，静默忽略，提升容错。
- **多服务端同名工具路由纠正** ：工具归属端点按实际拥有者优先，避免同名工具被路由到错误服务。

## **2026-05-15**

### **更新说明**

本周亮点：

- 新增 `ndjson` / `csv` 两种全局输出格式，在线电子表格（sheet，34 个命令）与知识库（wiki）命令参考正式上线.
- 钉钉文档支持从文件/管道写入长 Markdown。
- 多个文档命令修复需要执行一次 `dws cache refresh`，详见下文。

```
# 刷新本地命令目录缓存（本周多个修复需要）
dws cache refresh

# CSV 格式输出
dws todo task list --format csv
```

### **新增功能**

#### **输出格式扩展**

- **新增** `-f ndjson` **与** `-f csv` **全局输出格式** ：`ndjson` 每行一条紧凑 JSON，可直接接入 `jq -c` / 日志管道；`csv` 符合 RFC-4180（引号、换行、中文均正确处理），与 `-f table` 列解析对齐。通讯录、群聊、文档、邮箱、待办等命令的列表输出均能正确展开为行数据。

  - 示例：`dws contact user search --query 张 --format csv`

#### **在线电子表格与知识库参考上线**

- **在线电子表格（sheet）34 个命令参考落地** ：覆盖工作表管理、区域读写与追加、行列增删移动、单元格合并、查找替换、筛选视图、图片写入、异步导出（`submit_export_job` + `query_export_job` 两段式）

  - 示例：`dws sheet range read ...`, `dws sheet find --find "关键词"`
- **知识库（wiki）7 个命令参考落地** ：覆盖知识库空间的创建、查询、列表、搜索与成员管理。

  - 相关命令：`dws wiki space create/get/list/search`, `dws wiki member add/list/update`

#### **文档长内容写入**

- `dws doc update` **支持从文件读取 Markdown** ：新增 `--content-file <path>` 参数（与 `--content` 二选一），长文、表格密集的 Markdown 不再受 shell 转义困扰；`--content-file -` 支持从管道读入。

  > **[!NOTE]**
  >
  > 需先执行一次 `dws cache refresh` 生效。

  - 示例：`cat long.md | dws doc update --doc-id xxx --content-file -`

### 体验优化

#### **其他体验优化**

- **命令别名机制** ：信封 Schema 支持为命令注册别名（如 `range read` 也接受 `range get`）；`dws sheet find --query` 作为 `--find` 的隐藏别名可用，跨文档复制命令不再报 unknown flag（需 `dws cache refresh`）
- **参数纠错更智能** ：粘连参数拆分（如 `--limit100`）现在按参数类型校验，拼错的参数不再被静默改写，而是明确报 unknown flag。
- **未知参数错误附带可用参数列表** ：`-f json` 的 unknown-flag 错误体新增 `available_flags` 字段，Agent 无需解析 `--help` 即可自我恢复。
- **多步任务编排能力** ：信封 Schema 支持 Pipeline 声明"提交任务 → 轮询状态 → 下载结果"类多步流程，为导出等异步场景提供统一入口。

#### **兼容性说明（行为变更）**

- **嵌入式发行版禁止自升级** ：以嵌入方式分发的 CLI 执行 `dws upgrade` 会提前退出并给出明确提示，避免覆盖宿主管理的二进制。
- **群聊发消息必填** `--title`：`dws chat message send --group` 缺少 `--title` 时在本地直接报错（退出码 2），不再落到服务端返回误导性的"发群服务窗会话消息失败"；单聊同样必填。

### 问题优化

- **文档评论命令修复** ：`dws doc comment list/create/create-inline/reply` 报"未找到指定工具"的问题已通过市场元数据修正；请执行一次 `dws cache refresh` 使修复生效。
- **单聊发消息缺标题前置校验** ：单聊缺 `--title` 时本地直接提示，不再返回误导性错误。
- **Windows 授权链接不再被截断** ：PAT 授权 URL 中的 `&userCode=` 段此前被 `cmd start` 截断导致打开 0 权限页面；现改用完整的 URL 打开方式，并在输出中单独打印 `PAT_AUTHORIZATION_URL=` 便于宿主捕获。
- **在线表格文件下载前置拦截** ：`dws doc download` 对在线电子表格（axls）节点先做类型检查并本地拒绝，引导改用 sheet 区域工具，不再触发不必要的下载授权。
- **macOS 沙箱环境钥匙串回退** ：新增可选环境变量 `DWS_DISABLE_KEYCHAIN=1`，沙箱宿主（Keychain 被拦截）可切换为文件加密存储；默认行为不变，文件方案信任级别较低，请知悉后再启用。
- **插件正常退出不再刷 WARN** ：stdio 插件正常关闭时不再输出 `failed to stop stdio client` 噪音日志。

## **2026-05-08**

### **更新说明**

本周为稳定性修复周：

- 重点解决钉钉云盘命令错误路由、考勤统计命令不可用、HTTP 代理被忽略、登录复用过期凭证等问题，无新增命令。

```
# 考勤统计（月度）
dws attendance summary --stats-type month
```

### **新增功能**

本周无。

### **体验优化**

- **考勤统计补上关键参数** ：`dws attendance summary` 新增必填参数 `--stats-type`（`week` / `month`），命令从"不可用"恢复为可用。

  - 示例：`dws attendance summary --stats-type month`
- **帮助文案更准确** ：`dws chat message list` 明确 `nextCursor` 为不透明游标、需原样回传 `--cursor`；`dws chat message send-by-bot`, `dws report create` 的必填参数标注 `(必填)`；通讯录搜索示例统一为 `--query`。

### **问题优化**

- **钉钉云盘命令路由修复** ：`dws drive mkdir` / `dws drive download` 此前可能被错误路由到钉钉文档服务，出现"返回成功但实际未生效"的问题；现按产品维度优先解析端点，彻底消除同名工具冲突。
- **HTTP 代理生效** ：`HTTP_PROXY` / `HTTPS_PROXY` 环境变量此前被所有内置 HTTP 通道静默忽略，沙箱或内网代理环境无法使用；现已在 MCP，OpenAPI、注册表三个通道全部启用环境变量代理。
- **登录不再复用过期凭证** ：`dws login` 每次重新获取 MCP 描述信息，避免缓存的旧 clientId 导致持续认证失败。
- Hermes Skill 目录补齐：安装脚本现在会为已安装 Hermes 的用户自动填充 `~/.hermes/skills/dws/`，未安装用户无影响。

## **2026-05-01**

### **更新说明**

本周亮点：

- **邮箱（Mail）产品线上线** ，邮件搜索/收发命令落地；
- `dws api` **原始 OpenAPI 通道开放** ，无需封装即可直调钉钉开放平台接口；
- PAT 授权进入宿主托管模式。
- 命令总数达到 163 个、覆盖 14 个产品。

> **[!NOTE]**
>
> 建议通过 `dws upgrade` 升级，并关注兼容性说明中的退出码变更。

```
# 搜索邮件
dws mail message search --query "subject:周报"

# 直调钉钉开放平台接口
dws api GET /v1.0/contact/users/me
```

### **新增功能**

#### **邮箱产品上线**

- **钉钉邮箱命令落地** ：支持列出邮箱地址、KQL语法搜索邮件(按文件夹/发件人/日期等)、获取邮件全文与附件、发送邮件。

  - 相关命令：`dws mail mailbox list`, `dws mail message search`, `dws mail message get`, `dws mail message send`
  - 示例：`dws mail message search --query "from:someone@example.com"`

#### **原始 OpenAPI 通道** `dws api`

- **直调钉钉开放平台接口** ：无需编写 MCP 封装即可调用 `api.dingtalk.com` 与 `oapi.dingtalk.com` 接口，支持 GET/POST/PUT/PATCH/DELETE，JSON 参数、stdin 输入、dry-run 预览、`--jq` 过滤、自动翻页（`--page-all`）。

  - 示例：`dws api GET /v1.0/contact/users/me`
- **应用级令牌自动管理** ：自建应用凭证自动获取、缓存并在到期前刷新应用访问令牌，新旧两种 OpenAPI 形态通用。

#### **PAT 授权宿主托管**

- **宿主托管授权流程** ：Agent宿主设置`DINGTALK_DWS_AGENTCODE`后接管授权界面，权限拦截返回stderr JSON，宿主渲染UI后调用`dws pat chmod`授权并重放命令。

  - 相关命令：`dws pat chmod`, `dws pat browser-policy`
- **浏览器打开策略可控** ：`dws pat browser-policy --enabled <true|false>` 独立控制 CLI 是否可拉起浏览器。

### **体验优化**

#### **其他体验优化**

- **插件命令即时可见** ：stdio插件声明overlay时同步构建命令树，无需等待子进程握手；慢启动或失败插件不再导致命令"消失"。
- **插件产品不再被白名单隐藏** ：版本白名单与动态注册产品取并集，插件产品在`dws --help`中正常展示。
- **发消息必填** `--title` **说明明确** ：`dws chat message send` 的帮助文案与文档明确 `--title` 为必填项。
- **多版本缓存隔离** ：不同 edition 使用独立缓存分区，避免共享 `~/.dws` 缓存相互污染。

#### **兼容性说明（行为变更）**

- **PAT 退出码契约调整** ：PAT授权拦截统一使用退出码`4`；Discovery/缓存/协议协商失败统一使用退出码`6`。下游脚本需更新判断逻辑。
- `dws chat message send` **的 @ 参数仅限群聊** ：`--at-users`/`--at-all`/`--at-mobiles`在单聊模式下被显式拒绝，避免@意图被静默丢弃。

### **问题优化**

- **群聊 @ 提及恢复** ：`dws chat message send --group ...` 重新支持并正确转发 `--at-users`, `--at-all`, `--at-mobiles`。
- **群成员列表命令恢复** ：`dws chat group members list --id <openConversationId>` 恢复可达。
- **待办详情查询修复** ：`dws todo task get` 修复调用错误工具导致返回空结果的问题，恢复待办详情查询。
- **插件缓存防污染** ：插件发现返回空工具列表时不再覆盖已有缓存，避免偶发失败导致下次启动信息退化。
- **授权链接完整性** ：PAT授权链接原样保留query/hash内容；轮询兼容设备流旧格式。
- `dws pat chmod` **空结果处理** ：授权结果为空时返回明确错误，不再误判为成功。

## **2026-04-24**

### **更新说明**

本周聚焦 **群聊与 IM 消息能力全面扩展** ：

- 用户身份发消息、消息阅读与搜索、话题回复、@ 提及等能力一次性落地；
- 同时钉钉文档、AI 听记命令参考正式上线，并进行了大规模的参数命名标准化（请注意兼容性说明）。

```
# 以用户身份给群发消息
dws chat message send --group <openConversationId> --text "Hello"

# 查看我的 AI 听记
dws minutes list mine
```

### **新增功能**

#### **群聊与 IM 消息能力大扩展**

- **以用户身份发送消息** ：`dws chat message send` 支持以当前用户身份向群或单聊发送 Markdown 消息，支持 @ 所有人 / @ 指定成员、图片消息。

  - 示例：`dws chat message send --group xxx --text "已发布" --at-all`
- **消息阅读与检索全面开放** ：拉取会话消息、按时间范围拉取全部会话、话题回复、按发送人过滤、@ 我的消息、特别关注消息、未读会话、关键词搜索、会话信息、置顶会话。

  - 相关命令：`dws chat message list/list-all/list-topic-replies/list-by-sender/list-mentions/list-focused/list-unread-conversations/search/info`, `dws chat list-top-conversations`
- **个人消息发送** ：`dws chat message send-personal` 支持个人通道消息发送（敏感操作，执行前需确认）
- **组织级建群与找群** ：`dws chat group create-org` 创建组织全员群；`dws chat search-common` 按昵称搜索共同群聊，支持 AND/OR 匹配与游标分页。
- **机器人生命周期管理** ：`dws chat bot create` 创建企业机器人，`dws chat bot search-groups` 查询机器人所在群。
- **新增** `dws im` **别名** ：`dws im` 等价于 `dws chat`，意图更直观。

#### **钉钉文档与 AI 听记命令上线**

- **钉钉文档 16 个命令参考落地** ：覆盖文档检索（`search`/`list`/`info`/`read`）、创作（`create`/`update`/`folder create`）、文件上传下载、块级编辑（`block query/insert/update/delete`）与评论（`comment list/create/reply`）

  - 示例：`dws doc read --doc-id xxx`
- **AI 听记命令参考落地** ：覆盖听记列表（我的/共享/全部）、基本信息、AI 摘要、关键词、转写文本、提取待办、批量详情、标题修改，以及录音控制（开始/暂停/恢复/停止）

  - 示例：`dws minutes list mine`
- **AI 表格能力增强** ：新增仪表盘/图表工作流与两段式数据导出（`export data`）指引，`field create` 支持单字段模式。

#### **登录与授权体验**

- **PAT 授权错误可视化与自动重试** ：权限不足时输出可读的错误类型、提示与授权命令，完成授权后自动重试；也支持 `--format json` 输出。
- **终端登录被拒的引导优化** ：登录被拒绝时给出更清晰的提示与重试入口。

### **体验优化**

#### **其他体验优化**

- **插件启动提速** ：插件工具列表改从磁盘缓存读取，发现过程并行化，HTTP 冷启动预算从 4 秒压缩至数百毫秒。
- **插件管理更干净** ：移除插件时同步清除其配置项；第三方插件一律通过 `dws plugin install` 平等安装。
- **命令目录合并优化** ：多个服务条目可合并到同一命令子树，`dws chat --help` 不再出现重复条目。
- **发布全量命令索引** ：新增 `docs/command-index.md`，统一列出全部 159 个命令及适用场景说明。
- **Schema v3 扩展** ：支持位置参数、示例展示、默认值、互斥/必选参数组等更丰富的命令契约。

#### **兼容性说明（行为变更）**

- **大范围参数命名标准化** ：群聊、日历、钉钉云盘、AI 听记、通讯录、开放平台文档命令的参数名统一，请按新名称调整脚本：

  - 搜索类统一为 `--query`（原 `--keyword`）：`dws contact user search`, `dws contact dept search`, `dws devdoc article search`
  - 群聊会话参数统一为 `--group`（原 `--id`）、`--open-dingtalk-id`（原 `--open-id`）
  - `dws chat message list-by-sender` 改用 `--sender-user-id` / `--sender-open-dingtalk-id`
  - `dws drive list` 改用 `--max` / `--thumbnail`
  - `dws calendar event suggest` 改用 `--users` / `--duration` / `--timezone`
  - `dws minutes list mine/shared` 改用 `--max`，新增 `--query` / `--start` / `--end`
- **新增常用参数** ：`dws calendar event create/update` 新增 `--attendees`, `--open-dingtalk-ids`, `--timezone`；`dws chat message send` 新增文件消息参数；`dws todo task create` 新增 `--recurrence` 重复规则。

### **问题优化**

- `dws --help` **卡顿修复** ：插件端点不可达时的启动等待从约 10 秒限制到约 4 秒内。
- **插件子进程不再残留** ：退出与卸载插件时正确终止 stdio 子进程。
- **错误 JSON 输出到 stderr** ：`-f json` 模式下错误信息改从 stderr 输出，stdout 保持纯净，便于 CI 断言。
- **中文帮助完整本地化** ：插件与帮助命令的 `--help` 文案完成中文本地化。
- **设备流登录防御性重置** ：`--device` 登录前清理旧凭证状态并重新获取 clientID，修复此前 OAuth 登录后设备流异常要求 clientSecret 的问题。
- **单聊发送链路打通** ：`dws chat message send` 按 `--group` / `--user` / `--open-dingtalk-id` 自动路由，单聊发送端到端可用。

## **2026-04-17**

### **更新说明**

本周发布 v1.0.9 稳定版，是 v1.0.0 以来最大的一次更新：

- 插件系统正式上线，第三方 MCP 服务可作为一等命令接入；
- 同时新增 `dws doctor` 一站式诊断与 `dws config list` 配置总览，命令执行管线扩展为五阶段。

```
# 安装一个插件
dws plugin install <插件名或地址>

# 环境体检
dws doctor
```

### **新增功能**

#### **插件系统上线**

- **第三方 MCP 服务一键接入** ：`dws plugin install` 可将第三方 MCP 服务器注册为 CLI 命令，stdio 服务的工具自动成为 CLI 子命令，Streamable-HTTP 服务自动发现工具。

  - 相关命令：`dws plugin install`, `dws plugin list`, `dws plugin info`, `dws plugin enable`, `dws plugin disable`, `dws plugin remove`
- **插件开发脚手架** ：`dws plugin create` 一键生成插件模板（plugin.json，SKILL.md, hooks.json），`dws plugin dev` 支持源码目录直接注册调试。

  - 示例：`dws plugin create my-plugin`
- **插件独立凭证管理** ：第三方 MCP 服务可在 plugin.json 中声明独立的 HTTP 认证头，与钉钉 OAuth 互不干扰。
- **插件配置持久化** ：`dws plugin config set/get/list/unset` 持久化配置并自动注入环境变量，`${KEY}` 占位符自动解析，无需手动 export。
- **插件 Skill 同步** ：插件携带的 Skill 会在启动时自动同步到 Agent 目录。

#### **诊断与配置工具**

- **新增** `dws doctor`：一站式检查环境、登录与网络连通性，快速定位常见问题。

  - 示例：`dws doctor`
- **新增** `dws config list`：集中查看分散的各项配置。
- **恢复 Skill 市场检索** ：`dws skill find` / `dws skill get` 恢复可用。

### **体验优化**

- **命令执行管线升级为五阶段** ：Register → PreParse → PostParse → PreRequest → PostResponse，插件钩子可介入各阶段。
- **Schema 降级错误结构化** ：命令目录不可用时不再静默返回空结果，而是返回明确原因（未登录 / 市场不可达 / 运行时全部失败），并前置登录检查减少无效连接。
- **多服务并行发现提速** ：启动时的服务发现由串行改为并行，最长等待从多个 10 秒叠加降为单个 10 秒上限。
- **插件安装更灵活** ：plugin.json 的 `cli` 字段支持指向独立文件路径；MCP 工具列表不可用时可回退静态描述。

### **问题优化**

- **插件安全边界加固** ：插件安装仅允许 https/ssh 协议的 git 地址；ZIP 解压拒绝符号链接条目（防路径穿越）；构建产物必须位于插件目录内；阻止插件配置注入 `PATH`, `LD_PRELOAD` 等危险环境变量。
- **插件工具发现修复** ：修复 schema 标志参数与 HTTP 工具发现的问题；开发模式跳过最低版本检查。

## **2026-04-10**

### **更新说明**

本周发布 v1.0.8 稳定版：

- AI 表格命令族全面落地为 20 个静态命令，安装方式对齐 npm 规范并新增 npm 安装渠道。
- 同时强化命令执行超时处理。

> **[!NOTE]**
>
> 建议通过 `dws upgrade` 升级（需 v1.0.7 及以上版本支持自升级）。

```
# 或通过 npm 安装
npm install -g dingtalk-workspace-cli
```

### **新增功能**

#### **AI 表格命令族扩展**

- **AI 表格 20 个静态命令上线** ：覆盖 AI 表格（Base）、数据表、字段、记录、模板、附件的常用操作，替代此前的动态路由方式，命令提示与参数校验更明确。

  - 相关命令：`dws aitable base list/search/get/create/update`, `dws aitable table get/create/update`, `dws aitable field get/create/update`, `dws aitable record query/create/update`, `dws aitable template search`, `dws aitable attachment upload`
  - 示例：`dws aitable record query --base-id xxx --sheet-id yyy`

#### **安装渠道扩展**

- **新增 npm 安装方式** ：可通过 npm 安装 CLI，Skill 安装目录同步对齐 npm 规范，并新增 OpenClaw 智能体支持。

### **体验优化**

- **命令超时处理优化** ：优化命令执行超时、埋点与诊断逻辑，长耗时调用更稳定。
- **AI** **表格记录标签渲染优化** ：记录查询结果的标签字段展示更准确。

### **问题优化**

本周无。

## **2026-04-03**

### **更新说明**

钉钉工作空间 CLI（dws）本周正式发布：

- v1.0.0 首个公开版上线，带来 11 大产品线命令与一键安装；
- 随后一周内快速迭代至 v1.0.7，陆续补齐输出过滤、待办命令族、凭证自动持久化与 `dws upgrade` 自升级能力。

建议通过安装脚本获取最新版。

```
# macOS / Linux 一键安装
curl -fsSL https://raw.githubusercontent.com/DingTalk-Real-AI/dingtalk-workspace-cli/main/install.sh | bash

# 登录
dws auth login

# 自升级到最新版
dws upgrade
```

### **新增功能**

#### **首个公开版发布：11 大产品线一站式命令**

- **钉钉工作空间 CLI 正式发布** ：一条命令行即可操作钉钉核心产品能力，覆盖 AI 表格、OA 审批、考勤、日历、群聊与机器人消息、通讯录、开放平台文档、DING 消息、日志、待办、工作台。

  - 示例：`dws calendar event list`, `dws chat message send-by-bot`, `dws todo create`
- **OAuth 设备流登录** ：`dws auth login` 完成授权，令牌采用加密存储。
- **结构化输出** ：支持 `json` / `table` / `raw` 三种输出格式，以及 `--verbose`, `--debug`, `--dry-run`, `--yes`, `--timeout` 等全局参数。
- **一键安装与 Agent Skill** ：macOS / Linux / Windows 一行脚本安装，内置 Agent Skill 参考文档与 Bash/Zsh/Fish 命令补全。

  - 示例：`curl -fsSL .../install.sh | bash`

#### **登录与安全存储增强**

- **登录状态支持 JSON 输出** ：`dws auth login` 与 `dws auth status` 支持 `--format json`，便于脚本化处理。
- **系统钥匙串安全存储** ：凭证由跨平台钥匙串保管，配合原子写入避免配置损坏。

#### **输出过滤与输入容错**

- **新增** `--fields` **/** `--jq` **全局过滤** ：按需裁剪输出字段，支持 jq 表达式。

  - 示例：`dws contact user get --user xxx --jq '.name'`
- `--fields` **支持点路径与数组下标** ：如 `--fields response.content`, `response.items[0]`。
- `@file` **/** `@-` **输入语法** ：字符串类参数可直接从文件或标准输入读取，群聊消息内容支持从文件读入。
- **命令输入自动纠错** ：自动规范化参数大小写（`--userId` → `--user-id`）、拆分粘连参数（`--limit100` → `--limit 100`）、纠正近似拼写（`--limt` → `--limit`）

#### **待办命令族与 Schema 查询**

- **新增** `todo` **待办命令族** ：支持创建、更新、完成、查询、删除待办，支持 ISO-8601 截止时间与优先级。

  - 相关命令：`dws todo create`, `dws todo update`, `dws todo done`, `dws todo get`, `dws todo delete`
- `schema` **命令公开并支持表格输出** ：可查看命令契约与端点信息。

#### **凭证可靠性与自升级**

- **客户端凭证自动持久化** ：`--client-id` / `--client-secret` 自动保存，令牌过期后自动刷新。
- **错误诊断增强** ：错误信息中展示 trace\_id 与服务端错误码，支持 Normal / Verbose / Debug 三档详细度，便于定位问题。
- **危险命令交互确认** ：删除类操作执行前会请求确认，可用 `--yes` 跳过。
- **新增** `dws upgrade` **自升级** ：从 GitHub Releases 拉取新版本并原子替换，支持 macOS / Linux / Windows。

  - 示例：`dws upgrade`
- **新增** `dws version` **详情输出** ：支持 JSON 格式查看版本、架构、构建信息。

### **体验优化**

#### **其他体验优化**

- **日志（report）日期解析更灵活** ：日志相关命令提供更友好的日期解析与默认值。
- **首次使用引导简化** ：快速开始文档内联登录命令，上手路径更短。
- **OAuth 授权页面视觉升级** ：登录授权页面 UI 重新设计。

#### **兼容性说明（行为变更）**

- **默认输出格式改为 JSON** ：默认输出格式由 `table` 调整为 `json`；需要表格展示请使用 `-f table`。

### **问题优化**

- **登录安全检查收紧** ：CLI 登录开关检测由"失败放行"改为"失败拦截"，网络异常时引导用户检查网络或申请权限，避免误判为已授权。
- **子命令日志级别继承修复** ：`--verbose` / `--debug` 现在可正确被子命令继承，业务错误（HTTP 200 但失败）也会写入本地日志便于离线排查。
- **OAuth 回调竞态修复** ：授权回调先写响应再回传授权码，避免偶发登录失败。
