---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Armorial Authentication
name_suffix: Authentication
oauth_flows: []
overview: Armorial declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Armorial
provider_slug: armorial-io
scheme_count: 2
schemes:
- authorization_server: https://app.armorial.io/api/auth
  client_registration:
  - client ID metadata documents (CIMD)
  - dynamic client registration
  flows:
  - authorization_code
  metadata: https://app.armorial.io/.well-known/oauth-authorization-server
  name: OAuth 2.0 (MCP authorization)
  note: OAuth connections use PKCE and short-lived access tokens bound to the MCP server. Refresh tokens rotate on every use; a reused refresh token is refused.
  pkce: S256
  protected_resource_metadata: https://mcp.armorial.io/.well-known/oauth-protected-resource/mcp
  scopes:
  - brands:read
  - offline_access
  type: oauth2
- header: 'Authorization: Bearer arm_…'
  key_prefix: arm_
  name: API key
  note: Keys are read-only, act as the person who made them, are scoped to all or selected brands, expire in 30 days, 90 days, a year or never, and are stored as a hash. Up to 25 keys.
  scheme: bearer
  type: http
slug: armorial-io-authentication
source_filename: armorial-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Armorial authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://armorial.io/docs/api-keys\ndocs: https://armorial.io/docs/api-keys\nschemes:\n- name: OAuth 2.0 (MCP authorization)\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_server: https://app.armorial.io/api/auth\n  metadata: https://app.armorial.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.armorial.io/.well-known/oauth-protected-resource/mcp\n  client_registration:\n  - client ID metadata documents (CIMD)\n  - dynamic client registration\n  scopes:\n  - brands:read\n  - offline_access\n  note: OAuth connections use PKCE and short-lived access tokens bound to the MCP server. Refresh tokens rotate\n    on every use; a reused refresh token is refused.\n- name: API key\n  type: http\n  scheme: bearer\n  key_prefix: arm_\n  header: 'Authorization: Bearer arm_…'\n  note: Keys are read-only, act as the person who made them, are\
  \ scoped to all or selected brands, expire in 30\n    days, 90 days, a year or never, and are stored as a hash. Up to 25 keys.\ndocs_also:\n- https://armorial.io/docs/connect/other\n- https://armorial.io/docs/security\n"
source_yaml_url: https://artifacts.apis.io/armorial-io/authentication/armorial-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Brand Management
- Brand Guidelines
- MCP
- AI Agents
- Design Tokens
- Marketing Agencies
---
