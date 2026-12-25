---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Agensi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agensi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Agensi
provider_slug: agensi-io
scheme_count: 1
schemes:
- client_type: public
  discovery:
  - https://mcp.agensi.io/.well-known/oauth-protected-resource
  - https://mcp.agensi.io/.well-known/oauth-authorization-server
  - https://www.agensi.io/.well-known/oauth-authorization-server
  dynamic_client_registration: true
  flow: authorizationCode
  name: agensiOAuth
  note: 'Docs: ''No API keys. Only OAuth tokens are accepted.'' and ''One agent per account. When a new client receives its first token, every other client on that account loses access.'' Registration endpoint is quoted from https://www.agensi.io/docs/mcp-setup and /docs/troubleshooting; it was not called.'
  pkce: S256
  registration_endpoint: https://mcp.agensi.io/oauth/register
  scopes:
  - read
  - install
  token_lifetimes:
    access_token: 1 hour
    refresh_token: 30 days, rotated on every use; reusing an old refresh token revokes the connection
  type: oauth2
slug: agensi-io-authentication
source_filename: agensi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: searched\nsource: https://www.agensi.io/docs/mcp-server\ndocs: https://www.agensi.io/docs/mcp-server\nsummary: The Agensi MCP server accepts only OAuth 2.1 tokens (authorization code with PKCE, S256 only, public clients, open dynamic client registration). No API keys are issued or accepted.\nschemes:\n- name: agensiOAuth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  client_type: public\n  dynamic_client_registration: true\n  registration_endpoint: https://mcp.agensi.io/oauth/register\n  discovery:\n  - https://mcp.agensi.io/.well-known/oauth-protected-resource\n  - https://mcp.agensi.io/.well-known/oauth-authorization-server\n  - https://www.agensi.io/.well-known/oauth-authorization-server\n  scopes: [read, install]\n  token_lifetimes:\n    access_token: 1 hour\n    refresh_token: 30 days, rotated on every use; reusing an old refresh token revokes the connection\n  note: \"Docs: 'No API keys. Only OAuth tokens are accepted.' and\
  \ 'One agent per account. When a new client receives its first token, every other client on that account loses access.' Registration endpoint is quoted from https://www.agensi.io/docs/mcp-setup and /docs/troubleshooting; it was not called.\"\n"
source_yaml_url: https://artifacts.apis.io/agensi-io/authentication/agensi-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Agent Skills
- Marketplace
- MCP
- Model Context Protocol
- SKILL.md
- Developer Tools
---
