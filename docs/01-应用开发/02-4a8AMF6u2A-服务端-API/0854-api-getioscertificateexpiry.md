---
title: "查询专属钉钉ios端打包证书到期时间"
source_url: "https://open.dingtalk.com/document/development/api-getioscertificateexpiry"
namespace: "development"
slug: "api-getioscertificateexpiry"
group: "应用开发"
tab: "服务端 API"
breadcrumb: "专属钉钉 > 查询当前调用企业已保存的 iOS 证书有效期"
doc_id: "doc_1e14cc666dfd4398"
updated_at: "2026-12-28 15:04:18"
---

> Source: https://open.dingtalk.com/document/development/api-getioscertificateexpiry
> Path: 应用开发 / 服务端 API / 专属钉钉 > 查询当前调用企业已保存的 iOS 证书有效期
> Updated: 2026-12-28 15:04:18

# 查询专属钉钉ios端打包证书到期时间

查询组织专属钉钉ios端上传的打包证书到期时间

## 权限

要调用此API，需要以下权限之一。

| 应用类型 | 是否支持 | 权限 | API Explorer调试 |
| --- | --- | --- | --- |
| 企业内部应用 | 支持 | 专属钉钉专属app读写权限 | [API Explorer](https://open-dev.dingtalk.com/apiExplorer#/?devType=org&api=exclusive_1.0%23GetIosCertificateExpiry) |
| 第三方企业应用 | 暂不支持 | 专属钉钉专属app读写权限 | [API Explorer](https://open-dev.dingtalk.com/apiExplorer#/?devType=isv&api=exclusive_1.0%23GetIosCertificateExpiry) |
| 第三方个人应用 | 暂不支持 | 专属钉钉专属app读写权限 | [API Explorer](https://open-dev.dingtalk.com/apiExplorer#/?devType=personal&api=exclusive_1.0%23GetIosCertificateExpiry) |

## 请求方法

```
GET /v1.0/exclusive/app/getIosCertificateExpiry?type=Integer HTTP/1.1
x-acs-dingtalk-access-token:String
Content-Type:application/json
```

## Header参数

| 名称 | 类型 | 是否必填 | 描述 |
| --- | --- | --- | --- |
| x-acs-dingtalk-access-token | String | 是 | 调用该接口的访问凭证。如何获取不同应用的凭证请参考[访问凭证概述](https://open.dingtalk.com/document/app/authorization-overview)。 |

## Query参数

| 名称 | 类型 | 是否必填 | 描述 |
| --- | --- | --- | --- |
| type | Integer | 否 | ios证书类型,非必填，0:inhouse,1:abm |

## 返回参数

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| success | Boolean | 请求结果，true:成功，false:失败 |
| dingOpenErrcode | Integer | 错误码 |
| errorMsg | String | 错误描述 |
| result | Object | 返回结果 |
| refreshedAtMillis | Long | 最近一次快照的 Unix 毫秒时间戳。尚无快照时为空。 |
| certificates | Array | 证书信息列表 |
| certificateKey | String | 证书名称 |
| expiresAtMillis | Long | 证书过期时间 |

## 示例

**请求示例**

HTTP

```
GET /v1.0/exclusive/app/getIosCertificateExpiry?type=1 HTTP/1.1
Host:api.dingtalk.com
x-acs-dingtalk-access-token:tokenxxxxx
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
    public static com.aliyun.dingtalkexclusive_1_0.Client createClient() throws Exception {
        com.aliyun.teaopenapi.models.Config config = new com.aliyun.teaopenapi.models.Config();
        config.protocol = "https";
        config.regionId = "central";
        return new com.aliyun.dingtalkexclusive_1_0.Client(config);
    }

    public static void main(String[] args_) throws Exception {
        
        com.aliyun.dingtalkexclusive_1_0.Client client = Sample.createClient();
        com.aliyun.dingtalkexclusive_1_0.models.GetIosCertificateExpiryHeaders getIosCertificateExpiryHeaders = new com.aliyun.dingtalkexclusive_1_0.models.GetIosCertificateExpiryHeaders();
        getIosCertificateExpiryHeaders.xAcsDingtalkAccessToken = "<your access token>";
        com.aliyun.dingtalkexclusive_1_0.models.GetIosCertificateExpiryRequest getIosCertificateExpiryRequest = new com.aliyun.dingtalkexclusive_1_0.models.GetIosCertificateExpiryRequest()
                .setType(1);
        try {
            client.getIosCertificateExpiryWithOptions(getIosCertificateExpiryRequest, getIosCertificateExpiryHeaders, new com.aliyun.teautil.models.RuntimeOptions());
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

from alibabacloud_dingtalk.exclusive_1_0.client import Client as dingtalkexclusive_1_0Client
from alibabacloud_tea_openapi import models as open_api_models
from alibabacloud_dingtalk.exclusive_1_0 import models as dingtalkexclusive__1__0_models
from alibabacloud_tea_util import models as util_models
from alibabacloud_tea_util.client import Client as UtilClient

class Sample:
    def __init__(self):
        pass

    @staticmethod
    def create_client() -> dingtalkexclusive_1_0Client:
        """
        使用 Token 初始化账号Client
        @return: Client
        @throws Exception
        """
        config = open_api_models.Config()
        config.protocol = 'https'
        config.region_id = 'central'
        return dingtalkexclusive_1_0Client(config)

    @staticmethod
    def main(
        args: List[str],
    ) -> None:
        client = Sample.create_client()
        get_ios_certificate_expiry_headers = dingtalkexclusive__1__0_models.GetIosCertificateExpiryHeaders()
        get_ios_certificate_expiry_headers.x_acs_dingtalk_access_token = '<your access token>'
        get_ios_certificate_expiry_request = dingtalkexclusive__1__0_models.GetIosCertificateExpiryRequest(
            type=1
        )
        try:
            client.get_ios_certificate_expiry_with_options(get_ios_certificate_expiry_request, get_ios_certificate_expiry_headers, util_models.RuntimeOptions())
        except Exception as err:
            if not UtilClient.empty(err.code) and not UtilClient.empty(err.message):
                # err 中含有 code 和 message 属性，可帮助开发定位问题
                pass

    @staticmethod
    async def main_async(
        args: List[str],
    ) -> None:
        client = Sample.create_client()
        get_ios_certificate_expiry_headers = dingtalkexclusive__1__0_models.GetIosCertificateExpiryHeaders()
        get_ios_certificate_expiry_headers.x_acs_dingtalk_access_token = '<your access token>'
        get_ios_certificate_expiry_request = dingtalkexclusive__1__0_models.GetIosCertificateExpiryRequest(
            type=1
        )
        try:
            await client.get_ios_certificate_expiry_with_options_async(get_ios_certificate_expiry_request, get_ios_certificate_expiry_headers, util_models.RuntimeOptions())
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

use AlibabaCloud\SDK\Dingtalk\Vexclusive_1_0\Dingtalk;
use \Exception;
use AlibabaCloud\Tea\Exception\TeaError;
use AlibabaCloud\Tea\Utils\Utils;

use Darabonba\OpenApi\Models\Config;
use AlibabaCloud\SDK\Dingtalk\Vexclusive_1_0\Models\GetIosCertificateExpiryHeaders;
use AlibabaCloud\SDK\Dingtalk\Vexclusive_1_0\Models\GetIosCertificateExpiryRequest;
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
        $getIosCertificateExpiryHeaders = new GetIosCertificateExpiryHeaders([]);
        $getIosCertificateExpiryHeaders->xAcsDingtalkAccessToken = "<your access token>";
        $getIosCertificateExpiryRequest = new GetIosCertificateExpiryRequest([
            "type" => 1
        ]);
        try {
            $client->getIosCertificateExpiryWithOptions($getIosCertificateExpiryRequest, $getIosCertificateExpiryHeaders, new RuntimeOptions([]));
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
  dingtalkexclusive_1_0  "github.com/alibabacloud-go/dingtalk/exclusive_1_0"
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
func CreateClient () (_result *dingtalkexclusive_1_0.Client, _err error) {
  config := &openapi.Config{}
  config.Protocol = tea.String("https")
  config.RegionId = tea.String("central")
  _result = &dingtalkexclusive_1_0.Client{}
  _result, _err = dingtalkexclusive_1_0.NewClient(config)
  return _result, _err
}

func _main (args []*string) (_err error) {
  client, _err := CreateClient()
  if _err != nil {
    return _err
  }

  getIosCertificateExpiryHeaders := &dingtalkexclusive_1_0.GetIosCertificateExpiryHeaders{}
  getIosCertificateExpiryHeaders.XAcsDingtalkAccessToken = tea.String("<your access token>")
  getIosCertificateExpiryRequest := &dingtalkexclusive_1_0.GetIosCertificateExpiryRequest{
    Type: tea.Int32(1),
  }
  tryErr := func()(_e error) {
    defer func() {
      if r := tea.Recover(recover()); r != nil {
        _e = r
      }
    }()
    _, _err = client.GetIosCertificateExpiryWithOptions(getIosCertificateExpiryRequest, getIosCertificateExpiryHeaders, &util.RuntimeOptions{})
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
const dingtalkexclusive_1_0 = require('@alicloud/dingtalk/exclusive_1_0');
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
    return new dingtalkexclusive_1_0.default(config);
  }

  static async main(args) {
    let client = Client.createClient();
    let getIosCertificateExpiryHeaders = new dingtalkexclusive_1_0.GetIosCertificateExpiryHeaders({ });
    getIosCertificateExpiryHeaders.xAcsDingtalkAccessToken = '<your access token>';
    let getIosCertificateExpiryRequest = new dingtalkexclusive_1_0.GetIosCertificateExpiryRequest({
      type: 1,
    });
    try {
      await client.getIosCertificateExpiryWithOptions(getIosCertificateExpiryRequest, getIosCertificateExpiryHeaders, new Util.RuntimeOptions({ }));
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
        public static AlibabaCloud.SDK.Dingtalkexclusive_1_0.Client CreateClient()
        {
            AlibabaCloud.OpenApiClient.Models.Config config = new AlibabaCloud.OpenApiClient.Models.Config();
            config.Protocol = "https";
            config.RegionId = "central";
            return new AlibabaCloud.SDK.Dingtalkexclusive_1_0.Client(config);
        }

        public static void Main(string[] args)
        {
            AlibabaCloud.SDK.Dingtalkexclusive_1_0.Client client = CreateClient();
            AlibabaCloud.SDK.Dingtalkexclusive_1_0.Models.GetIosCertificateExpiryHeaders getIosCertificateExpiryHeaders = new AlibabaCloud.SDK.Dingtalkexclusive_1_0.Models.GetIosCertificateExpiryHeaders();
            getIosCertificateExpiryHeaders.XAcsDingtalkAccessToken = "<your access token>";
            AlibabaCloud.SDK.Dingtalkexclusive_1_0.Models.GetIosCertificateExpiryRequest getIosCertificateExpiryRequest = new AlibabaCloud.SDK.Dingtalkexclusive_1_0.Models.GetIosCertificateExpiryRequest
            {
                Type = 1,
            };
            try
            {
                client.GetIosCertificateExpiryWithOptions(getIosCertificateExpiryRequest, getIosCertificateExpiryHeaders, new AlibabaCloud.TeaUtil.Models.RuntimeOptions());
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

**返回示例**

```
HTTP/1.1 200 OK
Content-Type:application/json

{
  "success" : true,
  "dingOpenErrcode" : 1001,
  "errorMsg" : "参数异常",
  "result" : {
    "refreshedAtMillis" : 1779159793000,
    "certificates" : [ {
      "certificateKey" : "ios_abm_profile_test",
      "expiresAtMillis" : 1779159793000
    } ]
  }
}
```

## 错误码

| HttpCode | 错误码 | 错误信息 | 说明 |
| --- | --- | --- | --- |
| 500 | system.error | system.error | 系统异常 |
