---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: gmp-ai-action-api-openapi.yml
  format: yaml
  label: GMP.ai Action API
  slug: gmp-ai-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-action-api-openapi.yml
- filename: gmp-ai-ai-api-openapi.yml
  format: yaml
  label: GMP.ai AI API
  slug: gmp-ai-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-ai-api-openapi.yml
- filename: gmp-ai-default-api-openapi.yml
  format: yaml
  label: GMP.ai 대화 명령 API
  slug: gmp-ai-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-default-api-openapi.yml
- filename: gmp-ai-publish-api-openapi.yml
  format: yaml
  label: GMP.ai Publish API
  slug: gmp-ai-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-publish-api-openapi.yml
- filename: gmp-ai-write-api-openapi.yml
  format: yaml
  label: GMP.ai Write API
  slug: gmp-ai-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-write-api-openapi.yml
- filename: gmp-ai-read-api-openapi.yml
  format: yaml
  label: GMP.ai Read API
  slug: gmp-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmp-ai/openapi/gmp-ai-read-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: GMP.ai Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: GMP.ai secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: GMP.ai
provider_slug: gmp-ai
scheme_count: 4
schemes:
- bearerFormat: clapi_<hex40>
  name: bearer
  scheme: bearer
  sources:
  - openapi/gmp-ai-content-launcher-api-openapi.yml
  - openapi/gmp-ai-geocare-api-openapi.yml
  - openapi/gmp-ai-logger-act-api-openapi.yml
  - openapi/gmp-ai-smartdash-api-openapi.yml
  type: http
- in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/gmp-ai-content-launcher-api-openapi.yml
  type: apiKey
- in: query
  name: apiKeyQuery
  parameter: key
  sources:
  - openapi/gmp-ai-content-launcher-api-openapi.yml
  - openapi/gmp-ai-geocare-api-openapi.yml
  type: apiKey
- description: Supabase Auth OAuth 2.1(동적 클라이언트 등록 · PKCE). SmartDash 로그인 JWT 도 Bearer 로 받습니다.
  flows:
  - authorizationUrl: https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    scopes: 0
    tokenUrl: https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/token
  name: oauth2
  sources:
  - openapi/gmp-ai-logger-act-api-openapi.yml
  - openapi/gmp-ai-smartdash-api-openapi.yml
  type: oauth2
slug: gmp-ai-authentication
source_filename: gmp-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/gmp-ai-content-launcher-api-openapi.yml, openapi/gmp-ai-geocare-api-openapi.yml, openapi/gmp-ai-logger-act-api-openapi.yml, openapi/gmp-ai-smartdash-api-openapi.yml\n- https://daas.gmp.ai/docs\n- https://daas.gmp.ai/agent.md\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  - query\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: clapi_<hex40>\n  sources:\n  - openapi/gmp-ai-content-launcher-api-openapi.yml\n  - openapi/gmp-ai-geocare-api-openapi.yml\n  - openapi/gmp-ai-logger-act-api-openapi.yml\n  - openapi/gmp-ai-smartdash-api-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/gmp-ai-content-launcher-api-openapi.yml\n- name: apiKeyQuery\n  type: apiKey\n  in: query\n  parameter: key\n  sources:\n  - openapi/gmp-ai-content-launcher-api-openapi.yml\n  -\
  \ openapi/gmp-ai-geocare-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://cqlozjlezlpyzbirxavh.supabase.co/auth/v1/oauth/token\n    scopes: 0\n  description: Supabase Auth OAuth 2.1(동적 클라이언트 등록 · PKCE). SmartDash 로그인 JWT 도 Bearer 로 받습니다.\n  sources:\n  - openapi/gmp-ai-logger-act-api-openapi.yml\n  - openapi/gmp-ai-smartdash-api-openapi.yml\ndocs: https://daas.gmp.ai/docs\nkey_issuance:\n  url: https://daas.gmp.ai/console/keys\n  note: Keys are issued in the console and shown once (daas.gmp.ai/agent.md section 3).\nper_service:\n- service: GEOcare\n  auth: OAuth 2.1 (discovered from mcp.gmp.ai/.well-known) or personal token prefixed gmcp_\n- service: Content Launcher\n  auth: 'API key prefixed clmcp_ / clapi_ (Authorization: Bearer or x-api-key)'\n- service: AIR\n  auth: Console-issued X-API-Key\n- service: CANON\n  auth: OAuth 2.1 or X-API-Key\n\
  - service: SmartDash / LOGGER ACT\n  auth: OAuth 2.1 (Supabase Auth, DCR + PKCE) or personal API key prefixed sdk_\n- service: Public Data MCP\n  auth: none observed — initialize and tools/list answered 200 without a credential (2026-12-24)\nrest_headers: 'Authorization: Bearer <key or token> or X-API-Key: <key> (daas.gmp.ai/agent.md)'\nmcp_discovery: An MCP call without a token returns 401 with a WWW-Authenticate resource_metadata URL; clients follow it into OAuth 2.1 with dynamic client registration and PKCE (daas.gmp.ai/agent.md section 2).\n"
source_yaml_url: https://artifacts.apis.io/gmp-ai/authentication/gmp-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Marketing
- Advertising
- AI Search Optimization
- Content Marketing
- Data as a Service
- MCP
- South Korea
---
