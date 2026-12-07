# 删除筛选视图条件

doc_id: dsVzhzFDWF
completeness: full
archived: false
method: POST
endpoint: https://api.dingtalk.com/v1.0/doc/workbooks/{workbookId}/sheets/{sheetId}/filterViews/{filterViewId}/clearColumnFilterCriteria
api_version: v2-new
app_types: 企业内部应用
permissions: Document.Workbook.Write

## Request headers
- x-acs-dingtalk-access-token (String, required): 调用该接口的访问凭证，可调用获取企业内部应用的accessToken接口获取。

## Path params
- workbookId (String, required): 表格文件 ID ，知识库 API 返回的`nodeId(dentryUuid)`即是表格`workbookId`，可通过调用获取节点接口获取。
- sheetId (String, required): 工作表ID或名称，可调用获取所有工作表接口获取id和name。
- filterViewId (String, required): 筛选视图的 ID。

## Query params
- operatorId (String, required): 操作人的unionId，通过通过免登码获取用户信息或查询用户详情接口获取unionid参数值。 若操作人无权限，接口会报错`The operator has no permission`。

## Body
- column (Long, required): 列偏移量，相对于筛选视图范围首列，从 0 开始。例如筛选视图范围为 `B1:E10`，则 `column=0` 代表 B 列，`column=1` 代表 C 列。

## Returns
- optional: id(String)

## Limits
- none stated

source_url: https://open.dingtalk.com/document/development/api-clearfilterviewcriteria
updated_at: 2026-11-27 18:13:59
