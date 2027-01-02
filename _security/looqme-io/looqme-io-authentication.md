---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: looqme-io-authentication-api-openapi.yml
  format: yaml
  label: LOOQME Authentication API
  slug: looqme-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-authentication-api-openapi.yml
- filename: looqme-io-search-api-openapi.yml
  format: yaml
  label: LOOQME Search API
  slug: looqme-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-search-api-openapi.yml
- filename: looqme-io-usage-api-openapi.yml
  format: yaml
  label: LOOQME Usage API
  slug: looqme-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-usage-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: LOOQME Authentication
name_suffix: Authentication
oauth_flows: []
overview: LOOQME secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: LOOQME
provider_slug: looqme-io
scheme_count: 3
schemes:
- in: cookie
  name: cookieAuth
  parameter: sessionid
  sources:
  - openapi/looqme-io-openapi.yml
  type: apiKey
- description: Token-based authentication with required prefix "Token"
  format: 'Authorization: Token <your-token>'
  in: header
  name: tokenAuth
  obtain: Dashboard API Token page, or POST /api/v1/auth/login/ (email + password). The token does not expire; reissue on the dashboard to revoke.
  parameter: Authorization
  sources:
  - openapi/looqme-io-openapi.yml
  type: apiKey
- applies_to: https://getbuzz.looqme.io/mcp
  authorization_url: https://api.looqme.io/o/authorize/
  dynamic_client_registration: https://api.looqme.io/o/register/
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  note: Used by one-click MCP clients (claude.ai, ChatGPT, VS Code). CLI MCP clients send the dashboard token instead.
  scopes:
  - mcp:read
  - mcp:write
  sources:
  - https://api.looqme.io/.well-known/oauth-authorization-server
  - https://getbuzz.looqme.io/.well-known/oauth-protected-resource
  token_url: https://api.looqme.io/o/token/
  type: oauth2
slug: looqme-io-authentication
source_filename: looqme-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://getbuzz.looqme.io/api/public-schema/ (info.description Authentication) + https://getbuzz.looqme.io/ + https://api.looqme.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: sessionid\n  sources:\n  - openapi/looqme-io-openapi.yml\n- name: tokenAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Token-based authentication with required prefix \"Token\"\n  sources:\n  - openapi/looqme-io-openapi.yml\n  format: 'Authorization: Token <your-token>'\n  obtain: Dashboard API Token page, or POST /api/v1/auth/login/ (email + password). The token does not expire; reissue on the dashboard to revoke.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://getbuzz.looqme.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://api.looqme.io/o/authorize/\n\
  \  token_url: https://api.looqme.io/o/token/\n  scopes:\n  - mcp:read\n  - mcp:write\n  dynamic_client_registration: https://api.looqme.io/o/register/\n  sources:\n  - https://api.looqme.io/.well-known/oauth-authorization-server\n  - https://getbuzz.looqme.io/.well-known/oauth-protected-resource\n  note: Used by one-click MCP clients (claude.ai, ChatGPT, VS Code). CLI MCP clients send the dashboard token instead.\ndocs: https://getbuzz.looqme.io/api/public-docs/\n"
source_yaml_url: https://artifacts.apis.io/looqme-io/authentication/looqme-io-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Media Monitoring
- Social Listening
- Brand Monitoring
- Search
- MCP
- Ukraine
---
