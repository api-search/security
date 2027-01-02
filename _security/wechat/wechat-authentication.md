---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wechat-webhooks-asyncapi.yml
  format: yaml
  label: WeChat Pay APIv3 (Direct-Connect Merchant)
  slug: wechat-pay-apiv3-direct-merchant
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/wechat/asyncapi/wechat-webhooks-asyncapi.yml
- filename: wechat-webhooks-asyncapi.yml
  format: yaml
  label: WeChat Official Accounts API
  slug: wechat-official-accounts-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/wechat/asyncapi/wechat-webhooks-asyncapi.yml
- filename: wechat-webhooks-asyncapi.yml
  format: yaml
  label: WeChat Work (WeCom) API
  slug: wechat-work-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/wechat/asyncapi/wechat-webhooks-asyncapi.yml
- filename: wechat-access-token-api-openapi.yml
  format: yaml
  label: WeChat Access Token API
  slug: wechat-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wechat/openapi/wechat-access-token-api-openapi.yml
- filename: wechat-login-api-openapi.yml
  format: yaml
  label: WeChat Login API
  slug: wechat-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wechat/openapi/wechat-login-api-openapi.yml
- filename: wechat-user-information-api-openapi.yml
  format: yaml
  label: WeChat User Information API
  slug: wechat-user-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wechat/openapi/wechat-user-information-api-openapi.yml
auth_types: []
description: WeChat Web OAuth authentication for service accounts
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: WeChat Authentication
name_suffix: Authentication
oauth_flows: []
overview: WeChat declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: WeChat
provider_slug: wechat
scheme_count: 2
schemes:
- authorize_url: https://open.weixin.qq.com/connect/oauth2/authorize?appid=APPID&redirect_uri=REDIRECT_URI&response_type=code&scope=SCOPE&state=STATE#wechat_redirect
  evidence: '构造链接 开发者应按照下述规则构造授权链接： https://open.weixin.qq.com/connect/oauth2/authorize?appid = APPID & redirect_uri = REDIRECT_URI & response_type = code & scope = SCOPE & state = STATE #wechat_redirect'
  flows:
  - authorization_code
  how_to_obtain: Construct the authorization URL with the appid, redirect_uri, response_type=code, desired scope (snsapi_base or snsapi_userinfo), and state, then redirect the user to that URL. After user consent, the redirect_uri receives a code which is exchanged for an access_token via the token endpoint.
  name: WeChat Web OAuth
  scopes:
  - snsapi_base
  - snsapi_userinfo
  type: oauth2
- evidence: GET https://api.weixin.qq.com/sns/oauth2/access_token?appid = APPID & secret = SECRET & code = CODE & grant_type = authorization_code
  flows:
  - authorization_code
  how_to_obtain: Call the token endpoint with appid, secret, the code obtained from the authorization redirect, and grant_type=authorization_code to receive the access_token.
  name: WeChat Web Access Token
  token_url: https://api.weixin.qq.com/sns/oauth2/access_token
  type: oauth2
slug: wechat-authentication
source_filename: wechat-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.weixin.qq.com/doc/service/guide/h5/auth.html
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.weixin.qq.com/doc/service/guide/h5/auth.html\nsources:\n- https://developers.weixin.qq.com/doc/service/guide/h5/auth.html\n- https://developers.weixin.qq.com/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/creat_token.html\n- https://developers.weixin.qq.com/doc/oplatform/Third-party_Platforms/2.0/product/wxcloudrun_dev_token.html\n- https://developers.weixin.qq.com/doc/oplatform/Third-party_Platforms/2.0/getting_started/how_to_read.html\ndescription: WeChat Web OAuth authentication for service accounts\nschemes:\n- type: oauth2\n  name: WeChat Web OAuth\n  evidence: '构造链接 开发者应按照下述规则构造授权链接： https://open.weixin.qq.com/connect/oauth2/authorize?appid = APPID & redirect_uri = REDIRECT_URI & response_type\n    = code & scope = SCOPE & state = STATE #wechat_redirect'\n  flows:\n  - authorization_code\n  authorize_url: https://open.weixin.qq.com/connect/oauth2/authorize?appid=APPID&redirect_uri=REDIRECT_URI&response_type=code&scope=SCOPE&state=STATE#wechat_redirect\n\
  \  scopes:\n  - snsapi_base\n  - snsapi_userinfo\n  how_to_obtain: Construct the authorization URL with the appid, redirect_uri, response_type=code, desired scope (snsapi_base or snsapi_userinfo),\n    and state, then redirect the user to that URL. After user consent, the redirect_uri receives a code which is exchanged for an access_token\n    via the token endpoint.\n- type: oauth2\n  name: WeChat Web Access Token\n  evidence: GET https://api.weixin.qq.com/sns/oauth2/access_token?appid = APPID & secret = SECRET & code = CODE & grant_type = authorization_code\n  flows:\n  - authorization_code\n  token_url: https://api.weixin.qq.com/sns/oauth2/access_token\n  how_to_obtain: Call the token endpoint with appid, secret, the code obtained from the authorization redirect, and grant_type=authorization_code\n    to receive the access_token.\ndocs: https://developers.weixin.qq.com/doc/service/guide/h5/auth.html\n"
source_yaml_url: https://artifacts.apis.io/wechat/authentication/wechat-authentication.yml
summary_line: 2 schemes
tags:
- Messaging
- Social
- Payments
- Mini Programs
- Mini Games
- Official Accounts
- Enterprise Communication
- Cloud Hosting
- Video
- Identity
- China
- Super App
- Tencent
---
