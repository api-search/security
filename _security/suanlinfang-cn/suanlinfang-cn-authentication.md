---
anonymous_access: false
api_key_in: []
api_specs:
- filename: suanlinfang-cn-default-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 通用端点 API
  slug: suanlinfang-cn-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-default-api-openapi.yml
- filename: suanlinfang-cn-image-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 图片生成（Image） API
  slug: suanlinfang-cn-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-image-api-openapi.yml
- filename: suanlinfang-cn-stt-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 语音识别（STT） API
  slug: suanlinfang-cn-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-stt-api-openapi.yml
- filename: suanlinfang-cn-tts-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 语音合成（TTS） API
  slug: suanlinfang-cn-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-tts-api-openapi.yml
- filename: suanlinfang-cn-video-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 视频生成（Video） API
  slug: suanlinfang-cn-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-video-api-openapi.yml
auth_types:
- http-bearer
- apiKey
description: Authentication methods as documented on SuanLinFang AI pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SuanLinFang AI Capabilities Authentication
name_suffix: Authentication
oauth_flows: []
overview: SuanLinFang AI Capabilities secures its APIs with http-bearer and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SuanLinFang AI Capabilities
provider_slug: suanlinfang-cn
scheme_count: 2
schemes:
- authorize_url: https://suanlinfang.cn/oauth/authorize
  evidence: 本文档面向第三方智能体平台、连接器开发者与企业集成方，说明如何通过标准 OAuth 2.0（Authorization Code + PKCE S256） 引导用户完成算邻坊账号登录与授权，获取访问凭据并调用算邻坊远程 MCP Server（ https://suanlinfang.cn/mcp ）或 REST API（ https://suanlinfang.cn/v1 ）。
  header: Authorization
  how_to_obtain: Register a client (dynamic registration or pre‑assigned) to obtain a client_id and optional client_secret, then perform the Authorization Code flow with PKCE (S256) to receive an access_token.
  location: header
  name: OAuth 2.0
  token_url: https://suanlinfang.cn/oauth/token
  type: http-bearer
- evidence: '远程 MCP + API Key X-SLF-Api-Key: nk-... 或 Authorization: Bearer nk-... 个人开发者、Claude Code / Cursor / Cline 控制台创建 Key 直接配置，零对接门槛'
  header: X-SLF-Api-Key
  how_to_obtain: Create an API Key in the SuanLinFang console and use the provided nk-... value.
  location: header
  name: API Key
  type: apiKey
slug: suanlinfang-cn-authentication
source_filename: suanlinfang-cn-authentication.yml
source_heading: Authentication Profile
source_url: https://suanlinfang.cn/docs/guide/mcp-oauth.html
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://suanlinfang.cn/docs/guide/mcp-oauth.html\nsources:\n- https://suanlinfang.cn/docs/guide/mcp-oauth.html\n- https://suanlinfang.cn/docs/guide/auth-errors.html\n- https://suanlinfang.cn/translate/help/quickstart/\ndescription: Authentication methods as documented on SuanLinFang AI pages.\nschemes:\n- type: http-bearer\n  name: OAuth 2.0\n  evidence: 本文档面向第三方智能体平台、连接器开发者与企业集成方，说明如何通过标准 OAuth 2.0（Authorization Code + PKCE S256） 引导用户完成算邻坊账号登录与授权，获取访问凭据并调用算邻坊远程 MCP Server（ https://suanlinfang.cn/mcp\n    ）或 REST API（ https://suanlinfang.cn/v1 ）。\n  location: header\n  header: Authorization\n  token_url: https://suanlinfang.cn/oauth/token\n  authorize_url: https://suanlinfang.cn/oauth/authorize\n  how_to_obtain: Register a client (dynamic registration or pre‑assigned) to obtain a client_id and optional client_secret, then perform the Authorization\n    Code flow with PKCE (S256)\
  \ to receive an access_token.\n- type: apiKey\n  name: API Key\n  evidence: '远程 MCP + API Key X-SLF-Api-Key: nk-... 或 Authorization: Bearer nk-... 个人开发者、Claude Code / Cursor / Cline 控制台创建 Key 直接配置，零对接门槛'\n  location: header\n  header: X-SLF-Api-Key\n  how_to_obtain: Create an API Key in the SuanLinFang console and use the provided nk-... value.\ndocs: https://suanlinfang.cn/docs/guide/mcp-oauth.html\n"
source_yaml_url: https://artifacts.apis.io/suanlinfang-cn/authentication/suanlinfang-cn-authentication.yml
summary_line: http-bearer/apiKey · 2 schemes
tags:
- Company
---
