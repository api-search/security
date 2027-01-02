---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wepost247-com-account-api-openapi.yml
  format: yaml
  label: WePost247 Account API
  slug: wepost247-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-account-api-openapi.yml
- filename: wepost247-com-after-publishing-api-openapi.yml
  format: yaml
  label: WePost247 After publishing API
  slug: wepost247-com-after-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-after-publishing-api-openapi.yml
- filename: wepost247-com-connect-api-openapi.yml
  format: yaml
  label: WePost247 Connect API
  slug: wepost247-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-connect-api-openapi.yml
- filename: wepost247-com-drafts-api-openapi.yml
  format: yaml
  label: WePost247 Drafts API
  slug: wepost247-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-drafts-api-openapi.yml
- filename: wepost247-com-posting-api-openapi.yml
  format: yaml
  label: WePost247 Posting API
  slug: wepost247-com-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-posting-api-openapi.yml
- filename: wepost247-com-profiles-api-openapi.yml
  format: yaml
  label: WePost247 Profiles API
  slug: wepost247-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-profiles-api-openapi.yml
- filename: wepost247-com-scheduling-api-openapi.yml
  format: yaml
  label: WePost247 Scheduling API
  slug: wepost247-com-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-scheduling-api-openapi.yml
- filename: wepost247-com-teams-api-openapi.yml
  format: yaml
  label: WePost247 Teams API
  slug: wepost247-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-teams-api-openapi.yml
- filename: wepost247-com-webhooks-api-openapi.yml
  format: yaml
  label: WePost247 Webhooks API
  slug: wepost247-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: WePost247 Authentication
name_suffix: Authentication
oauth_flows: []
overview: WePost247 secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: WePost247
provider_slug: wepost247-com
scheme_count: 4
schemes:
- description: 'Every `/api` call is authenticated by sending `Authorization: Apikey mp_...`. Keys are created by the workspace owner in the dashboard (Settings → API keys). A key is shown once; only a SHA-256 hash is stored, so a lost key cannot be shown again. Up to 10 keys per workspace. A key acts as the owner of its workspace. HTTPS only; keep keys server-side.'
  format: Apikey mp_<64 hex characters>
  in: header
  lockout: An IP that sends 10 wrong API keys within 5 minutes receives 429 rate_limit_exceeded with Retry-After for 5 minutes, even with a good key.
  name: Apikey
  parameter: Authorization
  rotation: Delete and recreate in the dashboard; the deleted key stops working at once.
  sources:
  - https://wepost247.com/docs/authentication
  - openapi/wepost247-com-openapi.json
  type: apiKey
- description: White-label connect-link token. The only public call that takes it is GET /api/uploadposts/users/validate-jwt. A link works for 48 hours; only its hash is stored.
  format: wpc_...
  in: header
  name: ConnectToken
  parameter: X-Connect-Token
  sources:
  - https://wepost247.com/docs/connect
  - openapi/wepost247-com-openapi.json
  type: apiKey
- description: 'The hosted MCP server at https://wepost247.com/mcp accepts an API key as Authorization: Bearer mp_...; interactive clients may instead complete the OAuth 2.1 authorization-code with PKCE flow described below.'
  name: MCPBearer
  scheme: bearer
  sources:
  - https://wepost247.com/docs/mcp
  type: http
- access_token_ttl_seconds: 3600
  authorization_server_metadata: https://wepost247.com/.well-known/oauth-authorization-server
  dcr_endpoint: https://wepost247.com/oauth/register
  description: 'MCP connectors (Claude, ChatGPT, Claude Code, Cursor) sign in to the hosted MCP server with OAuth 2.1: dynamic client registration, authorization code with PKCE S256, 1-hour access tokens, 30-day refresh tokens rotated on every use, and revocation at /oauth/revoke.'
  dynamic_client_registration: true
  flow: authorizationCode
  name: MCPOAuth2
  pkce: S256
  protected_resource_metadata: https://wepost247.com/.well-known/oauth-protected-resource/mcp
  refresh_rotation: true
  refresh_token_ttl_days: 30
  revocation_endpoint: https://wepost247.com/oauth/revoke
  sources:
  - https://wepost247.com/docs/mcp
  type: oauth2
slug: wepost247-com-authentication
source_filename: wepost247-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://wepost247.com/docs/authentication\ndocs: https://wepost247.com/docs/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  notes: >-\n    Primary REST API authentication is an API key sent as `Authorization: Apikey mp_...`\n    on every `/api` call. Connect-link endpoints accept a short-lived connect token\n    (wpc_...) in the `X-Connect-Token` header. The hosted MCP server at\n    https://wepost247.com/mcp uses OAuth 2.1 (dynamic client registration, PKCE S256,\n    1-hour access tokens, 30-day rotating refresh tokens) with its own authorize and\n    token endpoints; an API key may also be sent to MCP as `Authorization: Bearer mp_...`.\nschemes:\n- name: Apikey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: Apikey mp_<64 hex characters>\n  description: >-\n    Every `/api` call is authenticated by sending `Authorization: Apikey mp_...`.\n    Keys are\
  \ created by the workspace owner in the dashboard (Settings → API keys).\n    A key is shown once; only a SHA-256 hash is stored, so a lost key cannot be\n    shown again. Up to 10 keys per workspace. A key acts as the owner of its\n    workspace. HTTPS only; keep keys server-side.\n  rotation: Delete and recreate in the dashboard; the deleted key stops working at once.\n  lockout: >-\n    An IP that sends 10 wrong API keys within 5 minutes receives 429\n    rate_limit_exceeded with Retry-After for 5 minutes, even with a good key.\n  sources:\n  - https://wepost247.com/docs/authentication\n  - openapi/wepost247-com-openapi.json\n- name: ConnectToken\n  type: apiKey\n  in: header\n  parameter: X-Connect-Token\n  format: wpc_...\n  description: >-\n    White-label connect-link token. The only public call that takes it is\n    GET /api/uploadposts/users/validate-jwt. A link works for 48 hours; only its\n    hash is stored.\n  sources:\n  - https://wepost247.com/docs/connect\n  - openapi/wepost247-com-openapi.json\n\
  - name: MCPBearer\n  type: http\n  scheme: bearer\n  description: >-\n    The hosted MCP server at https://wepost247.com/mcp accepts an API key as\n    Authorization: Bearer mp_...; interactive clients may instead complete the\n    OAuth 2.1 authorization-code with PKCE flow described below.\n  sources:\n  - https://wepost247.com/docs/mcp\n- name: MCPOAuth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  dcr_endpoint: https://wepost247.com/oauth/register\n  authorization_server_metadata: https://wepost247.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://wepost247.com/.well-known/oauth-protected-resource/mcp\n  revocation_endpoint: https://wepost247.com/oauth/revoke\n  access_token_ttl_seconds: 3600\n  refresh_token_ttl_days: 30\n  refresh_rotation: true\n  description: >-\n    MCP connectors (Claude, ChatGPT, Claude Code, Cursor) sign in to the hosted MCP\n    server with OAuth 2.1: dynamic client registration,\
  \ authorization code with\n    PKCE S256, 1-hour access tokens, 30-day refresh tokens rotated on every use,\n    and revocation at /oauth/revoke.\n  sources:\n  - https://wepost247.com/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/wepost247-com/authentication/wepost247-com-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Social Media
- Publishing
- Scheduling
- Content
- Webhook
- MCP
- Automation
- Posting
---
