---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ledgerwire Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ledgerwire declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ledgerwire
provider_slug: ledgerwire-io
scheme_count: 2
schemes:
- authorization_url: https://ledgerwire.io/authorize
  evidence: https://ledgerwire.io/.well-known/oauth-authorization-server (HTTP 200)
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_url: https://ledgerwire.io/register
  revocation_url: https://ledgerwire.io/revoke
  scopes:
  - offline_access
  token_endpoint_auth_methods:
  - none
  token_url: https://ledgerwire.io/token
  type: oauth2
- description: Claude Desktop, Cursor and Windsurf use a scoped token you can revoke anytime. MCP tokens are minted per device or agent and are independently revocable from the dashboard.
  evidence: https://ledgerwire.io/trust
  name: mcpBearerToken
  scheme: bearer
  type: http
slug: ledgerwire-io-authentication
source_filename: ledgerwire-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ledgerwire.io/llms.txt\n- https://ledgerwire.io/trust\n- https://ledgerwire.io/security\n- https://ledgerwire.io/.well-known/oauth-authorization-server\n- https://ledgerwire.io/.well-known/oauth-protected-resource\ndocs: https://ledgerwire.io/trust\nsummary: The MCP endpoint is an OAuth-protected resource (RFC 9728) whose authorization server is ledgerwire.io itself. claude.ai connects with OAuth 2.1 authorization code + PKCE (S256, public client, dynamic client registration endpoint advertised); Claude Desktop, Cursor and Windsurf use per-device MCP bearer tokens minted in and revocable from the dashboard. Bank credentials never reach Ledgerwire -- users sign in on their bank's page via Quiltt/Finicity.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://ledgerwire.io/authorize\n  token_url: https://ledgerwire.io/token\n  revocation_url: https://ledgerwire.io/revoke\n\
  \  registration_url: https://ledgerwire.io/register\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  scopes: [offline_access]\n  evidence: https://ledgerwire.io/.well-known/oauth-authorization-server (HTTP 200)\n- name: mcpBearerToken\n  type: http\n  scheme: bearer\n  description: 'Claude Desktop, Cursor and Windsurf use a scoped token you can revoke anytime. MCP tokens are minted per device or agent and are independently revocable from the dashboard.'\n  evidence: https://ledgerwire.io/trust\n"
source_yaml_url: https://artifacts.apis.io/ledgerwire-io/authentication/ledgerwire-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Banking
- Personal Finance
- MCP
- Open Banking
- Financial Data
- AI Agents
---
