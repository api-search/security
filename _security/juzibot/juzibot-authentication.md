---
anonymous_access: false
api_key_in: []
api_specs:
- filename: juzibot-default-api-openapi.yml
  format: yaml
  label: JuziBot 数据知识库 API
  slug: juzibot-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juzibot/openapi/juzibot-default-api-openapi.yml
- filename: juzibot-insight-open-api-api-openapi.yml
  format: yaml
  label: JuziBot Insight Open API
  slug: juzibot-insight-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juzibot/openapi/juzibot-insight-open-api-api-openapi.yml
- filename: juzibot-insight-open-api-faq-api-openapi.yml
  format: yaml
  label: JuziBot Insight Open API/知识库/FAQ API
  slug: juzibot-insight-open-api-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juzibot/openapi/juzibot-insight-open-api-faq-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: JuziBot Authentication
name_suffix: Authentication
oauth_flows: []
overview: JuziBot secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: JuziBot
provider_slug: juzibot
scheme_count: 3
schemes:
- description: 'API 访问令牌，通过 Authorization: Bearer <token> 方式传递'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/juzibot-insight-openapi.yml
  - https://jz-insight.apifox.cn/doc-2666721.md
  type: http
- name: ce
  note: Duplicate bearer scheme name exported by Apifox; same mechanism.
  scheme: bearer
  sources:
  - openapi/juzibot-insight-openapi.yml
  type: http
- name: bearer
  scheme: bearer
  sources:
  - openapi/juzibot-insight-openapi.yml
  type: http
slug: juzibot-authentication
source_filename: juzibot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://jz-insight.apifox.cn/doc-2666721.md\ndocs: https://jz-insight.apifox.cn/doc-2666721.md\nsummary:\n  types:\n  - http\n  primary: bearer\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API 访问令牌，通过 Authorization: Bearer <token> 方式传递'\n  sources:\n  - openapi/juzibot-insight-openapi.yml\n  - https://jz-insight.apifox.cn/doc-2666721.md\n- name: ce\n  type: http\n  scheme: bearer\n  note: Duplicate bearer scheme name exported by Apifox; same mechanism.\n  sources:\n  - openapi/juzibot-insight-openapi.yml\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/juzibot-insight-openapi.yml\ncredentials:\n  issuance: 'accessKeyId (访问密钥ID) and accessKeySecret (访问密钥密码) are obtained from the 秒懂后台 (Insight admin console), then exchanged for an accessToken via POST /openapi/get-access-token.'\n  token_endpoint: /openapi/get-access-token\n  token_lifetime_text: 新创建的`accessToken`有效期是2小时\n\
  \  expires_in_field: expiresIn\n  reuse_rule: 'Calling the token endpoint while a token with more than 30 minutes of validity exists returns the existing token; when the remaining validity is under 30 minutes a new token is issued and the old and new tokens are both valid.'\n  refresh_token: false\n  oauth2: false\nnote: Token endpoint semantics read from the docs only; the endpoint was not called.\n"
source_yaml_url: https://artifacts.apis.io/juzibot/authentication/juzibot-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Conversational AI
- Customer Service
- Enterprise Software
- Instant Messaging
- China
---
