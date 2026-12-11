---
title: "查询看鉴主任务详情及子任务列表"
source_url: "https://open.dingtalk.com/document/development/api-getkanjiantask"
namespace: "development"
slug: "api-getkanjiantask"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "视听智能服务 > DingTalk BV > 看鉴任务 > 查询看鉴主任务详情及子任务列表"
doc_id: "doc_07c44f17965d47bb"
updated_at: "2026-12-01 14:05:52"
---

> Source: https://open.dingtalk.com/document/development/api-getkanjiantask
> Path: 应用开发 / 服务端 API / 视听智能服务 > DingTalk BV > 看鉴任务 > 查询看鉴主任务详情及子任务列表
> Updated: 2026-12-01 14:05:52

# 查询看鉴主任务详情及子任务列表

调用本接口，按任务 ID 查询看鉴主任务详情及其子任务列表。

## **请求**

| **基本信息** | |
| --- | --- |
| HTTP URL | https://api.dingtalk.com/v1.0/dvi/bv/kanjian/tasks/detail |
| HTTP Method | GET |
| 支持的应用类型 | appType-企业内部应用 |
| 权限要求 | permission-Dvi.KanJian.Task.Read-钉钉AI看鉴任务数据读权限 |

### **请求头**

| 名称 | 类型 | 是否必填 | 描述 |
| --- | --- | --- | --- |
| x-acs-dingtalk-access-token | String | 是 | 调用该接口的访问凭证，通过调用[获取企业内部应用的accessToken](0036-obtain-the-access-token-of-an-internal-app.md)接口获取。 |

### **查询参数**

| 名称 | 类型 | 是否必填 | 描述 |
| --- | --- | --- | --- |
| taskId | String | 是 | 主任务 ID，可通过[分页查询看鉴任务列表](1300-api-listkanjiantasks.md)接口获取。 |

### **请求示例**

HTTP

```
GET /v1.0/dvi/bv/kanjian/tasks/detail?taskId=task0001 HTTP/1.1
Host:api.dingtalk.com
x-acs-dingtalk-access-token:f0917f2xxxx8901d52
Content-Type:application/json
```

Java

```
package com.aliyun.sample;

import com.aliyun.tea.*;

public class Sample {

    /**
     * <b>description</b> :
     * <p>使用 Token 初始化账号Client</p>
     * @return Client
     * 
     * @throws Exception
     */
    public static com.aliyun.dingtalkdvi_1_0.Client createClient() throws Exception {
        com.aliyun.teaopenapi.models.Config config = new com.aliyun.teaopenapi.models.Config();
        config.protocol = "https";
        config.regionId = "central";
        return new com.aliyun.dingtalkdvi_1_0.Client(config);
    }

    public static void main(String[] args_) throws Exception {
        
        com.aliyun.dingtalkdvi_1_0.Client client = Sample.createClient();
        com.aliyun.dingtalkdvi_1_0.models.GetKanjianTaskHeaders getKanjianTaskHeaders = new com.aliyun.dingtalkdvi_1_0.models.GetKanjianTaskHeaders();
        getKanjianTaskHeaders.xAcsDingtalkAccessToken = "<your access token>";
        com.aliyun.dingtalkdvi_1_0.models.GetKanjianTaskRequest getKanjianTaskRequest = new com.aliyun.dingtalkdvi_1_0.models.GetKanjianTaskRequest()
                .setTaskId("task0001");
        try {
            client.getKanjianTaskWithOptions(getKanjianTaskRequest, getKanjianTaskHeaders, new com.aliyun.teautil.models.RuntimeOptions());
        } catch (TeaException err) {
            if (!com.aliyun.teautil.Common.empty(err.code) && !com.aliyun.teautil.Common.empty(err.message)) {
                // err 中含有 code 和 message 属性，可帮助开发定位问题
            }

        } catch (Exception _err) {
            TeaException err = new TeaException(_err.getMessage(), _err);
            if (!com.aliyun.teautil.Common.empty(err.code) && !com.aliyun.teautil.Common.empty(err.message)) {
                // err 中含有 code 和 message 属性，可帮助开发定位问题
            }

        }        
    }
}
```

Python

```
# -*- coding: utf-8 -*-
# This file is auto-generated, don't edit it. Thanks.
import os
import sys
import json

from typing import List

from alibabacloud_dingtalk.dvi_1_0.client import Client as dingtalkdvi_1_0Client
from alibabacloud_tea_openapi import models as open_api_models
from alibabacloud_dingtalk.dvi_1_0 import models as dingtalkdvi__1__0_models
from alibabacloud_tea_util import models as util_models
from alibabacloud_tea_util.client import Client as UtilClient

class Sample:
    def __init__(self):
        pass

    @staticmethod
    def create_client() -> dingtalkdvi_1_0Client:
        """
        使用 Token 初始化账号Client
        @return: Client
        @throws Exception
        """
        config = open_api_models.Config()
        config.protocol = 'https'
        config.region_id = 'central'
        return dingtalkdvi_1_0Client(config)

    @staticmethod
    def main(
        args: List[str],
    ) -> None:
        client = Sample.create_client()
        get_kanjian_task_headers = dingtalkdvi__1__0_models.GetKanjianTaskHeaders()
        get_kanjian_task_headers.x_acs_dingtalk_access_token = '<your access token>'
        get_kanjian_task_request = dingtalkdvi__1__0_models.GetKanjianTaskRequest(
            task_id='task0001'
        )
        try:
            client.get_kanjian_task_with_options(get_kanjian_task_request, get_kanjian_task_headers, util_models.RuntimeOptions())
        except Exception as err:
            if not UtilClient.empty(err.code) and not UtilClient.empty(err.message):
                # err 中含有 code 和 message 属性，可帮助开发定位问题
                pass

    @staticmethod
    async def main_async(
        args: List[str],
    ) -> None:
        client = Sample.create_client()
        get_kanjian_task_headers = dingtalkdvi__1__0_models.GetKanjianTaskHeaders()
        get_kanjian_task_headers.x_acs_dingtalk_access_token = '<your access token>'
        get_kanjian_task_request = dingtalkdvi__1__0_models.GetKanjianTaskRequest(
            task_id='task0001'
        )
        try:
            await client.get_kanjian_task_with_options_async(get_kanjian_task_request, get_kanjian_task_headers, util_models.RuntimeOptions())
        except Exception as err:
            if not UtilClient.empty(err.code) and not UtilClient.empty(err.message):
                # err 中含有 code 和 message 属性，可帮助开发定位问题
                pass

if __name__ == '__main__':
    Sample.main(sys.argv[1:])
```

PHP

```
<?php

// This file is auto-generated, don't edit it. Thanks.
namespace AlibabaCloud\SDK\Sample;

use AlibabaCloud\SDK\Dingtalk\Vdvi_1_0\Dingtalk;
use \Exception;
use AlibabaCloud\Tea\Exception\TeaError;
use AlibabaCloud\Tea\Utils\Utils;

use Darabonba\OpenApi\Models\Config;
use AlibabaCloud\SDK\Dingtalk\Vdvi_1_0\Models\GetKanjianTaskHeaders;
use AlibabaCloud\SDK\Dingtalk\Vdvi_1_0\Models\GetKanjianTaskRequest;
use AlibabaCloud\Tea\Utils\Utils\RuntimeOptions;

class Sample {

    /**
     * 使用 Token 初始化账号Client
     * @return Dingtalk Client
     */
    public static function createClient(){
        $config = new Config([]);
        $config->protocol = "https";
        $config->regionId = "central";
        return new Dingtalk($config);
    }

    /**
     * @param string[] $args
     * @return void
     */
    public static function main($args){
        $client = self::createClient();
        $getKanjianTaskHeaders = new GetKanjianTaskHeaders([]);
        $getKanjianTaskHeaders->xAcsDingtalkAccessToken = "<your access token>";
        $getKanjianTaskRequest = new GetKanjianTaskRequest([
            "taskId" => "task0001"
        ]);
        try {
            $client->getKanjianTaskWithOptions($getKanjianTaskRequest, $getKanjianTaskHeaders, new RuntimeOptions([]));
        }
        catch (Exception $err) {
            if (!($err instanceof TeaError)) {
                $err = new TeaError([], $err->getMessage(), $err->getCode(), $err);
            }
            if (!Utils::empty_($err->code) && !Utils::empty_($err->message)) {
                // err 中含有 code 和 message 属性，可帮助开发定位问题
            }
        }
    }
}
$path = __DIR__ . \DIRECTORY_SEPARATOR . '..' . \DIRECTORY_SEPARATOR . 'vendor' . \DIRECTORY_SEPARATOR . 'autoload.php';
if (file_exists($path)) {
    require_once $path;
}
Sample::main(array_slice($argv, 1));
```

Go

```
package main

import (
  "encoding/json"
  "strings"
  "fmt"
  "os"
  util  "github.com/alibabacloud-go/tea-utils/v2/service"
  dingtalkdvi_1_0  "github.com/alibabacloud-go/dingtalk/dvi_1_0"
  openapi  "github.com/alibabacloud-go/darabonba-openapi/v2/client"
  "github.com/alibabacloud-go/tea/tea"
)

// Description:
// 
// 使用 Token 初始化账号Client
// 
// @return Client
// 
// @throws Exception
func CreateClient () (_result *dingtalkdvi_1_0.Client, _err error) {
  config := &openapi.Config{}
  config.Protocol = tea.String("https")
  config.RegionId = tea.String("central")
  _result = &dingtalkdvi_1_0.Client{}
  _result, _err = dingtalkdvi_1_0.NewClient(config)
  return _result, _err
}

func _main (args []*string) (_err error) {
  client, _err := CreateClient()
  if _err != nil {
    return _err
  }

  getKanjianTaskHeaders := &dingtalkdvi_1_0.GetKanjianTaskHeaders{}
  getKanjianTaskHeaders.XAcsDingtalkAccessToken = tea.String("<your access token>")
  getKanjianTaskRequest := &dingtalkdvi_1_0.GetKanjianTaskRequest{
    TaskId: tea.String("task0001"),
  }
  tryErr := func()(_e error) {
    defer func() {
      if r := tea.Recover(recover()); r != nil {
        _e = r
      }
    }()
    _, _err = client.GetKanjianTaskWithOptions(getKanjianTaskRequest, getKanjianTaskHeaders, &util.RuntimeOptions{})
    if _err != nil {
      return _err
    }

    return nil
  }()

  if tryErr != nil {
    var err = &tea.SDKError{}
    if _t, ok := tryErr.(*tea.SDKError); ok {
      err = _t
    } else {
      err.Message = tea.String(tryErr.Error())
    }
    if !tea.BoolValue(util.Empty(err.Code)) && !tea.BoolValue(util.Empty(err.Message)) {
      // err 中含有 code 和 message 属性，可帮助开发定位问题
    }

  }
  return _err
}

func main() {
  err := _main(tea.StringSlice(os.Args[1:]))
  if err != nil {
    panic(err)
  }
}
```

Node.js

```
'use strict';
// This file is auto-generated, don't edit it
const Util = require('@alicloud/tea-util');
const dingtalkdvi_1_0 = require('@alicloud/dingtalk/dvi_1_0');
const OpenApi = require('@alicloud/openapi-client');
const Tea = require('@alicloud/tea-typescript');

class Client {

  /**
   * 使用 Token 初始化账号Client
   * @return Client
   * @throws Exception
   */
  static createClient() {
    let config = new OpenApi.Config({ });
    config.protocol = 'https';
    config.regionId = 'central';
    return new dingtalkdvi_1_0.default(config);
  }

  static async main(args) {
    let client = Client.createClient();
    let getKanjianTaskHeaders = new dingtalkdvi_1_0.GetKanjianTaskHeaders({ });
    getKanjianTaskHeaders.xAcsDingtalkAccessToken = '<your access token>';
    let getKanjianTaskRequest = new dingtalkdvi_1_0.GetKanjianTaskRequest({
      taskId: 'task0001',
    });
    try {
      await client.getKanjianTaskWithOptions(getKanjianTaskRequest, getKanjianTaskHeaders, new Util.RuntimeOptions({ }));
    } catch (err) {
      if (!Util.default.empty(err.code) && !Util.default.empty(err.message)) {
        // err 中含有 code 和 message 属性，可帮助开发定位问题
      }

    }    
  }

}

exports.Client = Client;
Client.main(process.argv.slice(2));
```

C#

```
using Newtonsoft.Json;
using System;
using System.Collections;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;

using Tea;
using Tea.Utils;

namespace AlibabaCloud.SDK.Sample
{
    public class Sample 
    {

        /// <term><b>Description:</b></term>
        /// <description>
        /// <para>使用 Token 初始化账号Client</para>
        /// </description>
        /// 
        /// <returns>
        /// Client
        /// </returns>
        /// 
        /// <term><b>Exception:</b></term>
        /// Exception
        public static AlibabaCloud.SDK.Dingtalkdvi_1_0.Client CreateClient()
        {
            AlibabaCloud.OpenApiClient.Models.Config config = new AlibabaCloud.OpenApiClient.Models.Config();
            config.Protocol = "https";
            config.RegionId = "central";
            return new AlibabaCloud.SDK.Dingtalkdvi_1_0.Client(config);
        }

        public static void Main(string[] args)
        {
            AlibabaCloud.SDK.Dingtalkdvi_1_0.Client client = CreateClient();
            AlibabaCloud.SDK.Dingtalkdvi_1_0.Models.GetKanjianTaskHeaders getKanjianTaskHeaders = new AlibabaCloud.SDK.Dingtalkdvi_1_0.Models.GetKanjianTaskHeaders();
            getKanjianTaskHeaders.XAcsDingtalkAccessToken = "<your access token>";
            AlibabaCloud.SDK.Dingtalkdvi_1_0.Models.GetKanjianTaskRequest getKanjianTaskRequest = new AlibabaCloud.SDK.Dingtalkdvi_1_0.Models.GetKanjianTaskRequest
            {
                TaskId = "task0001",
            };
            try
            {
                client.GetKanjianTaskWithOptions(getKanjianTaskRequest, getKanjianTaskHeaders, new AlibabaCloud.TeaUtil.Models.RuntimeOptions());
            }
            catch (TeaException err)
            {
                if (!AlibabaCloud.TeaUtil.Common.Empty(err.Code) && !AlibabaCloud.TeaUtil.Common.Empty(err.Message))
                {
                    // err 中含有 code 和 message 属性，可帮助开发定位问题
                }
            }
            catch (Exception _err)
            {
                TeaException err = new TeaException(new Dictionary<string, object>
                {
                    { "message", _err.Message }
                });
                if (!AlibabaCloud.TeaUtil.Common.Empty(err.Code) && !AlibabaCloud.TeaUtil.Common.Empty(err.Message))
                {
                    // err 中含有 code 和 message 属性，可帮助开发定位问题
                }
            }
        }

    }
}
```

## **响应**

### **响应体**

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| result | Object | 业务结果。 |
| creatorUserId | String | 创建人 userId。 |
| description | String | 任务描述。 |
| gmtCreation | Long | 创建时间，毫秒时间戳。 |
| gmtModification | Long | 修改时间，毫秒时间戳。 |
| subTasks | Array | 子任务列表。 |
| instruction | String | 子任务说明。 |
| name | String | 子任务名称。 |
| options | Array of String | 选项值。 |
| taskId | String | 子任务 ID，与 `record.pageAnalysis` 的识别项 name 对应。 |
| type | String | 题型：   - **judge**：判断 - **choice**：选择 - **fill**：填空 |
| name | String | 任务名称。 |
| reportContent | String | 报告要求文本。 |
| status | String | 任务状态：   - **RUNNING**：运行中 - **END**：结束 - **CANCELED**：取消 |
| taskId | String | 主任务 ID。 |
| adminUserIds | Array of String | 任务管理员列表，查不到 userId 的成员不返回。 |
| executorUserIds | Array of String | 任务执行者列表，查不到 userId 的成员不返回。 |
| reportFields | Array | 结构化字段。 |
| id | String | 字段标识，只允许字母、数字、下划线，同一任务内唯一。 |
| label | String | 要求名称，默认最多 10 字，展示时使用。 |
| requirement | String | 口径说明，默认最多 1000 字，告诉模型这个字段怎么填。 |
| type | String | 字段类型   - **number**：数字 - **single\_select**：单选 - **multi\_select**：多选 - **string**：文本 |
| listVisible | Boolean | 记录列表是否透出该字段的结果：   - **true**：列表透出 - **false**（默认）：列表不透出 |
| options | Array | 选项,默认最多 10 项,number、string 不传。 |
| name | String | 选项名，默认最多 10 字，同一字段内唯一。 |
| description | String | 选项说明，默认最多 200 字。 |

### **响应体示例**

```
HTTP/1.1 200 OK
Content-Type:application/json

{
  "result" : {
    "creatorUserId" : "manager1234",
    "description" : "check shelf and price tags",
    "gmtCreation" : 1760000000000,
    "gmtModification" : 1760000060000,
    "subTasks" : [ {
      "instruction" : "is the shelf tidy",
      "name" : "shelf-check",
      "options" : [ "yes" ],
      "taskId" : "item0001",
      "type" : "judge"
    } ],
    "name" : "daily-check",
    "reportContent" : "summarize issues",
    "status" : "RUNNING",
    "taskId" : "task0001",
    "adminUserIds" : [ "admin0001" ],
    "executorUserIds" : [ "staff0002" ],
    "reportFields" : [ {
      "id" : "f2",
      "label" : "迎宾情况",
      "requirement" : "是否对每位进店顾客打招呼",
      "type" : "single_select",
      "listVisible" : false,
      "options" : [ {
        "name" : "已迎宾",
        "description" : "每位顾客进店都有打招呼"
      } ]
    } ]
  }
}
```

### **错误码**

若调用该接口报错，可根据错误信息在[全局错误码](0013-server-api-error-codes-1.md)文档中查找解决方案。

| HttpCode | 错误码 | 错误信息 | 说明 |
| --- | --- | --- | --- |
| 400 | param.empty | 参数为空。taskId 必填 | 参数为空。taskId 必填 |
| 400 | invalid.corpId | 企业标识无效 | 企业标识无效 |
| 400 | task.notFound | 任务不存在 | 任务不存在 |
| 400 | orgId.mismatch | 企业标识不一致 | 企业标识不一致 |
| 400 | no.permission | 无操作权限 | 无操作权限 |
| 400 | subTask.notSupported | 仅支持主任务，不支持子任务 | 仅支持主任务，不支持子任务 |
