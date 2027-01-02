---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wesing-default-api-openapi.yml
  format: yaml
  label: WeSing 基础类 API
  slug: wesing-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wesing/openapi/wesing-default-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: WeSing Authentication
name_suffix: Authentication
oauth_flows: []
overview: WeSing declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: WeSing
provider_slug: wesing
scheme_count: 3
schemes:
- companion_headers:
  - X-Open-App-ID
  description: 应用级鉴权 - an application-level access_token obtained server-side from POST /api/v2/getToken with appid + secret and grant_type=client_credential. One valid app-level token per appid at a time; must stay on the backend. Cannot call user or playback endpoints. X-Open-Id must NOT be sent with an app-level token.
  grant_type: client_credential
  header: X-Open-Access-Token
  in: header
  name: app-level-token
  refresh_token_lifetime: 一般为30天
  token_endpoint: https://api.kg.qq.com/api/v2/getToken
  type: apiKey
- access_token_lifetime: 用户态access_token有效期为2小时
  authorization_url: https://kg.qq.com/node/openoauth
  companion_headers:
  - X-Open-App-ID
  - X-Open-ID
  description: 用户级鉴权 - user access_token + openid obtained after QR-code login (oauth/v2/light_qr_code, light_qr_stat) or the web/H5 authorize redirect, exchanged at POST /oauth/v2/access_token. Only user-level tokens can call playback endpoints. The docs state the platform is built on the OAuth 2.0 standard (如何申请接入).
  flow: authorizationCode
  header: X-Open-Access-Token
  in: header
  name: user-level-token
  refresh_endpoint: https://api.kg.qq.com/oauth/v2/refresh_token
  refresh_token_lifetime: refresh_token的有效期默认30天 (最长可延长至180天)
  rotation: 刷新后有1分钟缓冲期，缓冲期后旧的access_token立即失效
  scopes:
  - snsapi_login
  token_endpoint: https://api.kg.qq.com/oauth/v2/access_token
  type: oauth2
- description: Payment-related requests carry a sign field - parameters except sign sorted a-z, joined with &, md5Key appended, MD5 as 32-char lowercase. Order delivery (订单发货) uses SHA1withRSA over base64 data with a partner-supplied public key.
  docs: https://1ylpbhz7xq.apifox.cn/3864843m0
  name: payment-request-signature
  type: signature
slug: wesing-authentication
source_filename: wesing-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://1ylpbhz7xq.apifox.cn/2354770m0\ndocs: https://1ylpbhz7xq.apifox.cn/2354770m0\nname: WeSing authentication\nnote: The OpenAPI declares no securitySchemes; auth is carried in custom headers on every operation (X-Open-App-ID, X-Open-Access-Token, X-Open-ID on 78-79 of 85 operations). This profile is read from the docs page 登录鉴权方式介绍V2（推荐）.\nschemes:\n- name: app-level-token\n  type: apiKey\n  in: header\n  header: X-Open-Access-Token\n  companion_headers: [X-Open-App-ID]\n  description: 应用级鉴权 - an application-level access_token obtained server-side from POST /api/v2/getToken with appid + secret and grant_type=client_credential. One valid app-level token per appid at a time; must stay on the backend. Cannot call user or playback endpoints. X-Open-Id must NOT be sent with an app-level token.\n  token_endpoint: https://api.kg.qq.com/api/v2/getToken\n  grant_type: client_credential\n  refresh_token_lifetime: 一般为30天\n- name:\
  \ user-level-token\n  type: oauth2\n  flow: authorizationCode\n  in: header\n  header: X-Open-Access-Token\n  companion_headers: [X-Open-App-ID, X-Open-ID]\n  description: 用户级鉴权 - user access_token + openid obtained after QR-code login (oauth/v2/light_qr_code, light_qr_stat) or the web/H5 authorize redirect, exchanged at POST /oauth/v2/access_token. Only user-level tokens can call playback endpoints. The docs state the platform is built on the OAuth 2.0 standard (如何申请接入).\n  authorization_url: https://kg.qq.com/node/openoauth\n  token_endpoint: https://api.kg.qq.com/oauth/v2/access_token\n  refresh_endpoint: https://api.kg.qq.com/oauth/v2/refresh_token\n  scopes: [snsapi_login]\n  access_token_lifetime: 用户态access_token有效期为2小时\n  refresh_token_lifetime: refresh_token的有效期默认30天 (最长可延长至180天)\n  rotation: 刷新后有1分钟缓冲期，缓冲期后旧的access_token立即失效\n- name: payment-request-signature\n  type: signature\n  description: Payment-related requests carry a sign field - parameters except sign sorted a-z, joined\
  \ with &, md5Key appended, MD5 as 32-char lowercase. Order delivery (订单发货) uses SHA1withRSA over base64 data with a partner-supplied public key.\n  docs: https://1ylpbhz7xq.apifox.cn/3864843m0\ncredentials_onboarding: appid/appsecret are issued after an email application to the open platform team (https://1ylpbhz7xq.apifox.cn/771504m0).\n"
source_yaml_url: https://artifacts.apis.io/wesing/authentication/wesing-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Karaoke
- Music
- Social Media
- Live Streaming
- Mobile App
- Consumer
- Tencent Music
---
