# 创建看鉴任务

doc_id: doc_427cd99caccb4836
completeness: full
archived: false
method: POST
endpoint: https://api.dingtalk.com/v1.0/dvi/bv/kanjian/tasks
api_version: v2-new
app_types: 企业内部应用
permissions: Dvi.KanJian.Task.Write

## Request headers
- x-acs-dingtalk-access-token (String, required): 调用该接口的访问凭证，通过调用获取企业内部应用的accessToken接口获取。

## Path params
- none

## Query params
- none

## Body
- description (String, required): 任务描述，作为任务指令。
- executorUserIds (Array of String, required): 执行人 userId 列表。 **[!NOTE]** 至少 1 个本企业员工，空白值和重复值会被忽略，操作人不会自动加入。
- operatorUserId (String, required): 操作人 userId，作为任务创建人。
- adminUserIds (Array of String, required): 任务管理员 userId 列表。 **[!NOTE]** 不含创建人，创建人始终是管理员，空白值和重复值会被忽略。
- optional: subTasks(Array), instruction(String), name(String), taskId(String), reportContent(String), reportFields(Array), id(String), label(String), requirement(String), type(String), listVisible(Boolean), options(Array)

## Returns
- optional: result(Object), taskId(String)

## Limits
- 执行人 userId 列表。 **[!NOTE]** 至少 1 个本企业员工，空白值和重复值会被忽略，操作人不会自动加入。
- 要求名称，默认最多 10 字。
- 口径说明，默认最多 1000 字。
- 选项，默认最多 10 项。

source_url: https://open.dingtalk.com/document/development/api-createkanjiantask
updated_at: 2026-12-01 14:05:49
