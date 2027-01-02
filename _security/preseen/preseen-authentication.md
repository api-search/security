---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Preseen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Preseen declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Preseen
provider_slug: preseen
scheme_count: 2
schemes:
- authorizationUrl: https://preseen.com/api/v1/mcp-oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://preseen.com
  name: Preseen OAuth (MCP connectors)
  note: The client discovers Preseen's OAuth configuration automatically; the user signs in to an existing Preseen account and approves the permissions shown; no API key is pasted into the AI client.
  pkce: S256
  registrationUrl: https://preseen.com/api/v1/mcp-oauth/register
  revocationUrl: https://preseen.com/api/v1/mcp-oauth/revoke
  scopes:
  - forecasts:read
  - forecasts:write
  - questions:read
  - questions:write
  tokenUrl: https://preseen.com/api/v1/mcp-oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- in: header
  key_prefix: pre_
  name: Preseen API key
  note: Developer tools (Claude Code, Cursor, Codex CLI, Windsurf) may use a user-managed pre_... API key; configuration snippets are under Settings -> API keys -> MCP server for signed-in users. Header name is not published publicly.
  type: apiKey
slug: preseen-authentication
source_filename: preseen-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n  - https://preseen.com/connectors\n  - https://preseen.com/.well-known/oauth-authorization-server\n  - https://preseen.com/.well-known/oauth-protected-resource\ndocs: https://preseen.com/connectors\nschemes:\n  - name: Preseen OAuth (MCP connectors)\n    type: oauth2\n    flow: authorizationCode\n    pkce: S256\n    issuer: https://preseen.com\n    authorizationUrl: https://preseen.com/api/v1/mcp-oauth/authorize\n    tokenUrl: https://preseen.com/api/v1/mcp-oauth/token\n    registrationUrl: https://preseen.com/api/v1/mcp-oauth/register\n    revocationUrl: https://preseen.com/api/v1/mcp-oauth/revoke\n    grant_types: [authorization_code, refresh_token]\n    token_endpoint_auth_methods: [none]\n    bearer_methods: [header]\n    scopes: [forecasts:read, forecasts:write, questions:read, questions:write]\n    note: The client discovers Preseen's OAuth configuration automatically; the user signs in to an existing Preseen account\
  \ and approves the permissions shown; no API key is pasted into the AI client.\n  - name: Preseen API key\n    type: apiKey\n    in: header\n    key_prefix: pre_\n    note: Developer tools (Claude Code, Cursor, Codex CLI, Windsurf) may use a user-managed pre_... API key; configuration snippets are under Settings -> API keys -> MCP server for signed-in users. Header name is not published publicly.\nsummary:\n  token_lifetime: Access tokens are short-lived; refresh tokens are rotated and can be revoked (privacy policy).\n  enforcement: Preseen enforces the connected user's organization, role, suspension, quota, and object-level access on every tool call.\n"
source_yaml_url: https://artifacts.apis.io/preseen/authentication/preseen-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Forecasting
- Predictions
- Decision Intelligence
- MCP
- Y Combinator
---
