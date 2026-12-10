# 企业活跃用户统计列表（部门维度）

doc_id: BwdzMrvZOz
completeness: partial
partial_reason: missing_basic_table,missing_method,missing_request_section,missing_response_section
archived: true
method: —
endpoint: https://oapi.dingtalk.com/topapi/kac/datav/dept/dau/list
api_version: v1-oapi
app_types: not_stated
permissions: not_stated

## Request headers
- none

## Path params
- none

## Query params
- access_token (String, required): 调用该接口的应用凭证，通过获取企业内部应用的access_token接口获取。

## Body
- request (Object, required): 请求对象。
- data_id (String, required): 日期标识。 例如：20220101。
- size (Number, required): 每页最大条目数，最大值100。
- cursor (Number, required): 分页游标。 - 如果是首次调用，该参数传0。 - 如果是非首次调用，该参数传上传调用返回的next_cursor。
- optional: deptId(String), superDeptId(String)

## Returns
- optional: errcode(Number), errmsg(String), result(Object), data(Object[]), daily_active_users(Number), dept_id(Number), dept_name(String), contacts_number(Number), pc_active_users(Number), app_active_users(Number), has_more(Boolean), next_cursor(Number)

## Limits
- 每页最大条目数，最大值100。
- > 为统一数据资产管理体验，钉钉数据资产平台已整合原分散的数据服务。本接口及另外 60 个数据资产类OpenAPI 已于 2023 年 9 月 1 日停止新权限申请，本文档同步迁入「历史文档」目录。

source_url: https://open.dingtalk.com/document/development/query-the-statistics-of-active-users-in-a-department-of
updated_at: 2026-11-27 15:33:43
