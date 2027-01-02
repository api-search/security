---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: AIxEnergy Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIxEnergy declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: AIxEnergy
provider_slug: aixenergy-io
scheme_count: 4
schemes:
- access_token_lifetime: 1 hour
  authorization_url: https://map.aixenergy.io/authorize
  default_scope: mcp:read
  flow: authorization_code
  note: OAuth 2.1 authorization server with Dynamic Client Registration and Client ID Metadata Documents; used by Claude, ChatGPT, Cursor and MCP Inspector.
  pkce: S256
  refresh_token_lifetime: 30 days
  refresh_token_rotation: true
  registration_endpoint: https://map.aixenergy.io/register
  revocation_endpoint: https://map.aixenergy.io/revoke
  token_prefixes:
    access: aix_oat_
    refresh: aix_ort_
  token_url: https://map.aixenergy.io/token
  type: oauth2
- name: Personal API Token
  note: Member-scoped token created after signing in at https://map.aixenergy.io/mcp, for scripts, CLI tools and local MCP configs.
  scheme: bearer
  token_prefix: aix_pat_
  type: http
- name: Scoped API Key
  note: Permanent service tokens.
  scheme: bearer
  token_prefix:
  - aix_mcp_
  - aix_live_
  type: http
- name: AIxEnergy Member Bearer Token
  note: Signed HMAC tokens representing active Data & MCP, Apps or Analyst subscriptions; Ghost member JWTs are also accepted.
  scheme: bearer
  type: http
slug: aixenergy-io-authentication
source_filename: aixenergy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://map.aixenergy.io/docs/mcp#authentication\ndocs: https://map.aixenergy.io/docs/mcp\nschemes:\n- type: oauth2\n  flow: authorization_code\n  pkce: S256\n  authorization_url: https://map.aixenergy.io/authorize\n  token_url: https://map.aixenergy.io/token\n  registration_endpoint: https://map.aixenergy.io/register\n  revocation_endpoint: https://map.aixenergy.io/revoke\n  refresh_token_rotation: true\n  token_prefixes:\n    access: aix_oat_\n    refresh: aix_ort_\n  access_token_lifetime: 1 hour\n  refresh_token_lifetime: 30 days\n  default_scope: mcp:read\n  note: OAuth 2.1 authorization server with Dynamic Client Registration and Client ID Metadata Documents; used by Claude, ChatGPT, Cursor and MCP Inspector.\n- type: http\n  scheme: bearer\n  name: Personal API Token\n  token_prefix: aix_pat_\n  note: Member-scoped token created after signing in at https://map.aixenergy.io/mcp, for scripts, CLI tools and local MCP configs.\n\
  - type: http\n  scheme: bearer\n  name: Scoped API Key\n  token_prefix:\n  - aix_mcp_\n  - aix_live_\n  note: Permanent service tokens.\n- type: http\n  scheme: bearer\n  name: AIxEnergy Member Bearer Token\n  note: Signed HMAC tokens representing active Data & MCP, Apps or Analyst subscriptions; Ghost member JWTs are also accepted.\ndiscovery:\n  protected_resource_metadata: https://map.aixenergy.io/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://map.aixenergy.io/.well-known/oauth-authorization-server\n  bearer_methods_supported:\n  - header\n"
source_yaml_url: https://artifacts.apis.io/aixenergy-io/authentication/aixenergy-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Energy
- Data Center
- Power Grid
- MCP
- Geospatial
- Interconnection Queues
- Market Intelligence
---
