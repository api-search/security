---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Endos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Endos declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Endos
provider_slug: endos-io
scheme_count: 1
schemes:
- applies_to: https://app.endos.io/mcp
  authorization_url: https://app.endos.io/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  name: EndosOAuth
  pkce: S256
  registration_url: https://app.endos.io/oauth/register
  revocation_url: https://app.endos.io/oauth/revoke
  scopes:
  - tools
  - offline_access
  token_url: https://app.endos.io/oauth/token
  type: oauth2
slug: endos-io-authentication
source_filename: endos-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.endos.io/.well-known/oauth-authorization-server; https://endos.io/llms.txt\ndocs: https://endos.io/llms.txt\nsummary: 'OAuth 2.x authorization code with PKCE (S256 only), public clients (token_endpoint_auth_methods_supported: none), dynamic client registration and client ID metadata documents supported; tokens are audience-bound to Endos and refresh tokens rotate on each use.'\nschemes:\n- name: EndosOAuth\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://app.endos.io/oauth/authorize\n  token_url: https://app.endos.io/oauth/token\n  revocation_url: https://app.endos.io/oauth/revoke\n  registration_url: https://app.endos.io/oauth/register\n  pkce: S256\n  scopes:\n  - tools\n  - offline_access\n  bearer_methods:\n  - header\n  applies_to: https://app.endos.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/endos-io/authentication/endos-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- AI Agents
- Agent Security
- Governance
- OAuth
- x402
- Data Loss Prevention
---
