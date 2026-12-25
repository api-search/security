---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zelos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zelos declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Zelos
provider_slug: zelosc72b
scheme_count: 3
schemes:
- api: zelosc72b:zelos-open-api
  credential_issuance: 认证用的appid -- 跟相关对接人员（例如销售）申请 (appid is requested from a Zelos contact such as sales; downloaded from 运营管理平台->用户权限->公司对接配置)
  description: 除了token获取的接口,其他接口的请求,必须携带token的header用于校验身份信息 -- every call except token retrieval carries a header named token.
  expiry: data.expiresAfter = 1440 (minutes)
  header: token
  in: header
  name: token
  token_endpoint:
    method: POST
    request_fields:
    - appId
    - appKey
    response_fields:
    - data.token
    - data.expiresAfter
    - data.id
    url: https://auth.zelostech.com.cn/app/accessToken
  token_format: JWT (HS256, per the published example)
  type: apiKey
- api: zelosc72b:zelos-ecosystem-open-api
  expiry: data.expiresAfter = 1440 (minutes)
  header: token
  in: header
  name: token
  source: https://zopen.zelostech.com.cn/tos-docs/open/documentCenter/%E7%94%9F%E6%80%81%E5%BC%80%E6%94%BEAPI%E6%96%87%E6%A1%A3V1.0.md
  token_endpoint:
    method: POST
    request_fields:
    - appId
    - apiKey
    response_fields:
    - data.token
    - data.expiresAfter
    - data.id
    url: https://zopen-gateway.zelostech.com.cn/api/accessToken
  type: apiKey
- api: zelosc72b:zelos-open-api (push)
  description: 需要企业提供给九识mqtt server的host，用户名和密码 -- for the push channel the partner supplies its own MQTT server host, username and password; Zelos publishes to topics prefixed with an organizationCode it provides.
  name: mqtt-broker-credentials
  source: https://zopen.zelostech.com.cn/tos-docs/open/documentCenter/%E4%B9%9D%E8%AF%86%E9%80%9A%E7%94%A8%E6%8E%A8%E9%80%81%E6%96%87%E6%A1%A3V2.15.md
  type: other
slug: zelosc72b-authentication
source_filename: zelosc72b-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource:\n- https://zopen.zelostech.com.cn/tos-docs/open/documentCenter/%E4%B9%9D%E8%AF%86%E5%BC%80%E6%94%BEapi%E6%96%87%E6%A1%A3V3.7.md\n- https://zopen.zelostech.com.cn/tos-docs/open/documentCenter/%E7%94%9F%E6%80%81%E5%BC%80%E6%94%BEAPI%E6%96%87%E6%A1%A3V1.0.md\ndocs: https://zopen.zelostech.com.cn/tos-docs/open/documentCenter/%E4%B9%9D%E8%AF%86%E5%BC%80%E6%94%BEapi%E6%96%87%E6%A1%A3V3.7.md\nname: Zelos authentication\nschemes:\n- name: token\n  type: apiKey\n  in: header\n  header: token\n  api: zelosc72b:zelos-open-api\n  description: 除了token获取的接口,其他接口的请求,必须携带token的header用于校验身份信息 -- every call except token retrieval carries a header named token.\n  token_endpoint:\n    method: POST\n    url: https://auth.zelostech.com.cn/app/accessToken\n    request_fields: [appId, appKey]\n    response_fields: [data.token, data.expiresAfter, data.id]\n  token_format: JWT (HS256, per the published example)\n  expiry: data.expiresAfter = 1440 (minutes)\n\
  \  credential_issuance: 认证用的appid -- 跟相关对接人员（例如销售）申请 (appid is requested from a Zelos contact such as sales; downloaded from 运营管理平台->用户权限->公司对接配置)\n- name: token\n  type: apiKey\n  in: header\n  header: token\n  api: zelosc72b:zelos-ecosystem-open-api\n  source: https://zopen.zelostech.com.cn/tos-docs/open/documentCenter/%E7%94%9F%E6%80%81%E5%BC%80%E6%94%BEAPI%E6%96%87%E6%A1%A3V1.0.md\n  token_endpoint:\n    method: POST\n    url: https://zopen-gateway.zelostech.com.cn/api/accessToken\n    request_fields: [appId, apiKey]\n    response_fields: [data.token, data.expiresAfter, data.id]\n  expiry: data.expiresAfter = 1440 (minutes)\n- name: mqtt-broker-credentials\n  type: other\n  api: zelosc72b:zelos-open-api (push)\n  source: https://zopen.zelostech.com.cn/tos-docs/open/documentCenter/%E4%B9%9D%E8%AF%86%E9%80%9A%E7%94%A8%E6%8E%A8%E9%80%81%E6%96%87%E6%A1%A3V2.15.md\n  description: 需要企业提供给九识mqtt server的host，用户名和密码 -- for the push channel the partner supplies its own MQTT server host, username\
  \ and password; Zelos publishes to topics prefixed with an organizationCode it provides.\noauth2: false\nnote: Credentials are issued manually by Zelos; there is no self-service signup or OAuth. The token endpoints were read from the docs and were NOT called (probe-safety rule).\n"
source_yaml_url: https://artifacts.apis.io/zelosc72b/authentication/zelosc72b-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Autonomous Driving
- Autonomous Vehicles
- Logistics
- Delivery
- Robotics
- Artificial Intelligence
- China
---
