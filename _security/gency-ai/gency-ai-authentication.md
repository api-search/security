---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gency-ai-openapi-generated.yml
  format: yaml
  label: GENCY OpenAPI
  slug: gency-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gency-ai/openapi/_ae-authored/gency-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GENCY Authentication
name_suffix: Authentication
oauth_flows: []
overview: GENCY declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: GENCY
provider_slug: gency-ai
scheme_count: 2
schemes:
- header: X-API-Key
  in: header
  key_format: gency_key_…
  name: ApiKeyAuth
  type: apiKey
  use: Server-to-server calls on your own team's data. Issued per app in the developer portal (INTERNAL apps only); starts inactive and must be toggled active; activating it creates a Bot user on the team.
- access_token_ttl_seconds: 3600
  client_id_format: gency_client_…
  flows:
    authorizationCode:
      authorizationUrl: https://openapi.gency.ai/oauth/authorize
      pkce: S256
      refresh: grant_type=refresh_token
      tokenUrl: https://openapi.gency.ai/oauth/token
    clientCredentials:
      note: INTERNAL apps only; blocked for EXTERNAL apps.
      tokenUrl: https://openapi.gency.ai/oauth/token
  introspection_endpoint: https://openapi.gency.ai/oauth/introspect
  metadata: https://openapi.gency.ai/.well-known/oauth-authorization-server
  name: OAuth2
  revocation_endpoint: https://openapi.gency.ai/oauth/revoke
  scopes:
  - product:read
  - product:write
  - team:read
  - team:write
  - user:read
  token_type: Bearer
  type: oauth2
slug: gency-ai-authentication
source_filename: gency-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: GENCY authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://developers.gency.ai/llm/api-reference/authentication.md\ndocs: https://developers.gency.ai/llm/api-reference/authentication.md\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: X-API-Key\n  key_format: gency_key_…\n  use: Server-to-server calls on your own team's data. Issued per app in the developer portal (INTERNAL apps only); starts inactive and must be toggled active; activating it creates a Bot user on the team.\n- name: OAuth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://openapi.gency.ai/oauth/authorize\n      tokenUrl: https://openapi.gency.ai/oauth/token\n      pkce: S256\n      refresh: grant_type=refresh_token\n    clientCredentials:\n      tokenUrl: https://openapi.gency.ai/oauth/token\n      note: INTERNAL apps only; blocked for EXTERNAL apps.\n  token_type: Bearer\n  access_token_ttl_seconds: 3600\n  revocation_endpoint:\
  \ https://openapi.gency.ai/oauth/revoke\n  introspection_endpoint: https://openapi.gency.ai/oauth/introspect\n  metadata: https://openapi.gency.ai/.well-known/oauth-authorization-server\n  client_id_format: gency_client_…\n  scopes:\n  - product:read\n  - product:write\n  - team:read\n  - team:write\n  - user:read\napp_types:\n- type: INTERNAL\n  master: fixed at app creation\n  api_key: allowed\n  client_credentials: allowed\n- type: EXTERNAL\n  master: chosen by the user via /oauth/auth/select-master\n  api_key: blocked\n  client_credentials: blocked\nnotes:\n- New apps are created with no scopes; every call fails with 400 \"Insufficient scope\" until scopes are saved under App > Permission management.\n- The official MCP server (@gency-ai/gency-mcp) authenticates with OAuth only and ignores API keys.\ndocs_pages:\n- https://developers.gency.ai/llm/api-reference/authentication.md\n- https://developers.gency.ai/llm/api-reference/oauth-endpoints.md\n- https://developers.gency.ai/llm/guides/credentials.md\n\
  - https://docs.gency.ai/en/developers/oauth/\n"
source_yaml_url: https://artifacts.apis.io/gency-ai/authentication/gency-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Image Generation
- E-Commerce
- Product Content
- Fashion
- MCP
- OAuth
- Webhook
- South Korea
---
