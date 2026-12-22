---
title: "概述"
source_url: "https://open.dingtalk.com/document/development/holiday-management-describe"
namespace: "development"
slug: "holiday-management-describe"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "考勤 > 假期管理 > 概述"
doc_id: "f933Zw9pYu"
updated_at: "2026-12-22 18:18:10"
---

> Source: https://open.dingtalk.com/document/development/holiday-management-describe
> Path: 应用开发 / 服务端 API / 考勤 > 假期管理 > 概述
> Updated: 2026-12-22 18:18:10

# 概述

企业都有假期的发放规则，例如根据企业员工的职位发放不同的假期余额。目前钉钉假期规则不支持此类定制化逻辑。钉钉开放假期相关的接口，满足企业更多的定制化场景。

> **[!IMPORTANT]**
>
> 在调用假期接口前，确保已经在开发者后台申请了接口权限。

## 权限申请

在调用假期管理相关接口前，需要先申请接口权限：

1. 登录[开发者后台](https://open-dev.dingtalk.com/#/appMgr/provider/eapp/53642/1)，然后单击目标应用。
2. 单击**权限管理**，然后单击**考勤**。![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/7540958661/p517870.png)
3. 添加假期管理相关接口权限，然后单击**申请权限**或**批量申请**。

   > **[!NOTE]**
   >
   > 如果接口申请被拒绝，可在**申请栏**中找到**假期管理**的接口权限，然后将鼠标移至**已拒绝**上查看拒绝原因。

   ![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/6540958661/p517881.png)

## 场景一：同步假期规则

企业可以根据使用提供的假期API，将企业已有的假期发放规则同步到钉钉假期管理系统（[钉钉管理后台](https://oa.dingtalk.com) **> 工作台 > 应用管理 > OA审批**）。![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/7540958661/p517891.png)

然后在请假表单设计中使用钉钉提供的审批出勤套件，自动进行假期余额计算，并同步到钉钉考勤应用。![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/7540958661/p517890.png)

## 场景二：企业内部假期余额同步到钉钉审批

企业有内部的假期发放规则，希望将内部假期余额同步到钉钉审批时，可通过以下接口实现（以企业内部应用为例）：

1. 调用[初始化假期余额](0241-initialize-holiday-balance.md)接口。
2. 管理员[钉钉管理后台](https://oa.dingtalk.com) **> 工作台 > 应用管理 > OA审批 > 假期管理 > 员工假期余额**，查看更新后的员工余额。![image](https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/6540958661/p517894.png)

## 场景三：企业自有加班审批流，加班时长转调休余额

1. 调用[添加假期规则](0237-add-holiday-rules.md)创建 `bizType=lieu_leave` 的调休规则（一个企业仅一个；`extras` 有效期规则必传）。
2. 区分两条路径：

   - 使用钉钉加班审批：默认加班时长自动计入调休余额，无需额外开发；
   - 使用企业自有加班审批流：订阅审批结果事件，审批通过后调用[批量更新假期余额]增加余额。
3. 调用要点：`leave_code` 必须为 API 创建的假期类型；时长按百分之一折算（如加班 2 小时传 `quota_num_per_hour=200`）；建议 `reason` 填加班单号便于对账；更新为在原余额上累加，不影响已消耗额度。
4. 结果核对：[查询假期余额](0240-query-holiday-balance.md)查当前额度，[批量查询员工假期余额变更记录](0245-batch-query-employee-leave-balance-change-record.md)查每笔增减流水。
