---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BCDock Authentication
name_suffix: Authentication
oauth_flows: []
overview: BCDock declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: BCDock
provider_slug: bcdock-io
scheme_count: 3
schemes:
- description: 'Long-lived, scope-bounded API keys prefixed bdk_, minted in the portal (Profile -> API keys) or by bcdock auth login (OTP exchange). Sent as Authorization: Bearer bdk_...; BCDOCK_TOKEN env var for CI/agents.'
  docs: https://docs.bcdock.io/reference/api-keys/
  key_prefix: bdk_
  name: apiKey-bearer
  scheme: bearer
  type: http
- bearerFormat: JWT
  description: 15-minute access + 7-day refresh JWTs, used mostly by the portal in browser sessions; implicit scopes.
  name: jwt
  scheme: bearer
  type: http
- authorization_server_metadata: https://api.bcdock.io/.well-known/oauth-authorization-server
  authorization_servers:
  - https://api.bcdock.io
  code_challenge_methods_supported:
  - S256
  description: Remote MCP server sign-in with a BCDock account (Claude, VS Code Copilot); authorization server https://api.bcdock.io advertised in RFC 9728 protected resource metadata.
  evidence: https://api.bcdock.io/.well-known/oauth-protected-resource
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://api.bcdock.io
  name: oauth2-mcp
  scopes:
  - env:read
  - env:write
  scopes_supported:
  - env:read
  - env:write
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
slug: bcdock-io-authentication
source_filename: bcdock-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: BCDock authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.bcdock.io/cli/auth/\ndocs: https://docs.bcdock.io/cli/auth/\nschemes:\n- name: apiKey-bearer\n  type: http\n  scheme: bearer\n  description: 'Long-lived, scope-bounded API keys prefixed bdk_, minted in the portal (Profile -> API keys) or\n    by bcdock auth login (OTP exchange). Sent as Authorization: Bearer bdk_...; BCDOCK_TOKEN env var for CI/agents.'\n  key_prefix: bdk_\n  docs: https://docs.bcdock.io/reference/api-keys/\n- name: jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 15-minute access + 7-day refresh JWTs, used mostly by the portal in browser sessions; implicit scopes.\n- name: oauth2-mcp\n  type: oauth2\n  description: Remote MCP server sign-in with a BCDock account (Claude, VS Code Copilot); authorization server https://api.bcdock.io\n    advertised in RFC 9728 protected resource metadata.\n  authorization_servers:\n  - https://api.bcdock.io\n\
  \  scopes:\n  - env:read\n  - env:write\n  evidence: https://api.bcdock.io/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://api.bcdock.io/.well-known/oauth-authorization-server\n  issuer: https://api.bcdock.io\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  code_challenge_methods_supported:\n  - S256\n  scopes_supported:\n  - env:read\n  - env:write\n  token_endpoint_auth_methods_supported:\n  - none\nnotes:\n- An API key cannot create another API key (403); keys are minted only in the portal or by the OTP login path.\n- Adding company members needs a signed-in portal session; no API key can do it.\n"
source_yaml_url: https://artifacts.apis.io/bcdock-io/authentication/bcdock-io-authentication.yml
summary_line: 3 schemes
tags:
- Business Central
- Microsoft Dynamics 365
- Sandbox
- Developer Tools
- CLI
- MCP
- ERP
- CI/CD
- Company
---
