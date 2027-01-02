---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Uniubi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Uniubi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Uniubi
provider_slug: uniubi
scheme_count: 1
schemes:
- header: token
  in: header
  lifetime_text: token 有效期为 24 小时，过期后需再次获取；建议定时更新 token，比如每 20 小时更新一次
  name: wo-token
  note: 所有请求 token 及其他参数都写在 header 中 (token and all other parameters go in headers). Credentials are an appKey/appSecret pair issued per application (projectGuid). No OAuth is documented.
  obtain:
    headers:
      appKey: 应用 Key，创建应用时生成，可在应用详情中查看
      sign: MD5-32(appKey+timestamp+appSecret)，MD5 加密，32 位小写
      timestamp: 当前时间，Unix 毫秒时间戳
    operation: GET https://wo-api.uni-ubi.com/v1/{projectGuid}/auth
    response_field: data
  type: apiKey
slug: uniubi-authentication
source_filename: uniubi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.uni-ubi.com/wo/apis/V2.1/authenticate.html\ndocs: https://api.uni-ubi.com/wo/apis/V2.1/authenticate.html\nschemes:\n- name: wo-token\n  type: apiKey\n  in: header\n  header: token\n  obtain:\n    operation: GET https://wo-api.uni-ubi.com/v1/{projectGuid}/auth\n    headers:\n      appKey: 应用 Key，创建应用时生成，可在应用详情中查看\n      timestamp: 当前时间，Unix 毫秒时间戳\n      sign: MD5-32(appKey+timestamp+appSecret)，MD5 加密，32 位小写\n    response_field: data\n  lifetime_text: token 有效期为 24 小时，过期后需再次获取；建议定时更新 token，比如每 20 小时更新一次\n  note: 所有请求 token 及其他参数都写在 header 中 (token and all other parameters go in headers). Credentials are an appKey/appSecret pair\n    issued per application (projectGuid). No OAuth is documented.\n"
source_yaml_url: https://artifacts.apis.io/uniubi/authentication/uniubi-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AIoT
- Artificial Intelligence
- Facial Recognition
- IoT
- Computer Vision
- Robotics
- Access Control
---
