---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rubiconnect-campaigns-api-openapi.yml
  format: yaml
  label: RubiConnect Campaigns API
  slug: rubiconnect-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-campaigns-api-openapi.yml
- filename: rubiconnect-capabilities-api-openapi.yml
  format: yaml
  label: RubiConnect Capabilities API
  slug: rubiconnect-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-capabilities-api-openapi.yml
- filename: rubiconnect-messages-api-openapi.yml
  format: yaml
  label: RubiConnect Messages API
  slug: rubiconnect-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-messages-api-openapi.yml
- filename: rubiconnect-webhooks-api-openapi.yml
  format: yaml
  label: RubiConnect Webhooks API
  slug: rubiconnect-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-webhooks-api-openapi.yml
- filename: rubiconnect-flows-api-openapi.yml
  format: yaml
  label: RubiConnect Flows API
  slug: rubiconnect-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-flows-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: RubiConnect Authentication
name_suffix: Authentication
oauth_flows: []
overview: RubiConnect secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RubiConnect
provider_slug: rubiconnect
scheme_count: 3
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - https://console.rubiconnect.com/openapi.json
  type: apiKey
- name: BearerAuth
  scheme: bearer
  sources:
  - https://console.rubiconnect.com/openapi.json
  type: http
- authorizationUrl: https://console.rubiconnect.com/en/authorize
  flow: authorizationCode
  name: OAuth2
  pkce:
  - S256
  scopes:
  - mcp:read
  - mcp:write
  - mcp
  sources:
  - https://console.rubiconnect.com/openapi.json
  - https://console.rubiconnect.com/.well-known/oauth-authorization-server
  tokenUrl: https://console.rubiconnect.com/api/oauth/token
  type: oauth2
  version: OAuth 2.1
slug: rubiconnect-authentication
source_filename: rubiconnect-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://console.rubiconnect.com/openapi.json (components.securitySchemes) + https://console.rubiconnect.com/.well-known/oauth-authorization-server (HTTP 200, 2026-12-03) + https://github.com/zarelan/rubiconnect-mcp\n  README\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  api_key_prefix: rc_live_\n  oauth:\n    flow: authorization_code\n    pkce:\n    - S256\n    dynamic_client_registration: true\n    authorization_endpoint: https://console.rubiconnect.com/en/authorize\n    token_endpoint: https://console.rubiconnect.com/api/oauth/token\n    registration_endpoint: https://console.rubiconnect.com/api/oauth/register\n    scopes:\n    - mcp:read\n    - mcp:write\n    - mcp\n    applies_to: hosted MCP server and REST API (OAuth2 scheme declared in the REST OpenAPI)\n    version: OAuth 2.1\n    revocation_endpoint: https://console.rubiconnect.com/api/oauth/revoke\nschemes:\n- name: ApiKeyAuth\n\
  \  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - https://console.rubiconnect.com/openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - https://console.rubiconnect.com/openapi.json\n- name: OAuth2\n  type: oauth2\n  flow: authorizationCode\n  version: OAuth 2.1\n  authorizationUrl: https://console.rubiconnect.com/en/authorize\n  tokenUrl: https://console.rubiconnect.com/api/oauth/token\n  pkce:\n  - S256\n  scopes:\n  - mcp:read\n  - mcp:write\n  - mcp\n  sources:\n  - https://console.rubiconnect.com/openapi.json\n  - https://console.rubiconnect.com/.well-known/oauth-authorization-server\ndocs: https://github.com/zarelan/rubiconnect-mcp#-authentication-oauth-21--least-privilege-scopes\n"
source_yaml_url: https://artifacts.apis.io/rubiconnect/authentication/rubiconnect-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- CPaaS
- Communications APIs
- Business Messaging
- RCS
- WhatsApp Business
- SMS
- Marketing & Campaigns
- Conversational AI
- MCP
- AI Agents
---
