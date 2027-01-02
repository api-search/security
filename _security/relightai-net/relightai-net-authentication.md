---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: relightai.net Authentication
name_suffix: Authentication
oauth_flows: []
overview: relightai.net declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: relightai.net
provider_slug: relightai-net
scheme_count: 2
schemes:
- applies_to: https://relightai.net/mcp
  authorizationUrl: https://relightai.net/api/auth/mcp/authorize
  evidence: https://relightai.net/.well-known/oauth-authorization-server
  flow: authorizationCode
  name: oauth2
  pkce: S256
  registration: https://relightai.net/api/auth/mcp/register
  revocation: https://relightai.net/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  tokenUrl: https://relightai.net/api/auth/mcp/token
  type: oauth2
- applies_to: https://relightai.net/mcp
  description: Scripts and agents can send a key from Settings → API keys as a bearer header instead of using OAuth. Keys come with every plan and every credit pack.
  evidence: https://relightai.net/mcp-server
  name: api-key-bearer
  scheme: bearer
  type: http
slug: relightai-net-authentication
source_filename: relightai-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://relightai.net/mcp-server\ndocs: https://relightai.net/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorizationUrl: https://relightai.net/api/auth/mcp/authorize\n  tokenUrl: https://relightai.net/api/auth/mcp/token\n  registration: https://relightai.net/api/auth/mcp/register\n  revocation: https://relightai.net/api/auth/mcp/revoke\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  applies_to: https://relightai.net/mcp\n  evidence: https://relightai.net/.well-known/oauth-authorization-server\n- name: api-key-bearer\n  type: http\n  scheme: bearer\n  description: Scripts and agents can send a key from Settings → API keys as a bearer header instead of using OAuth. Keys come with every plan and every credit pack.\n  applies_to: https://relightai.net/mcp\n  evidence: https://relightai.net/mcp-server\nnote: A 403 with an API key means the account has\
  \ no active plan or credit pack (per the setup guide).\n"
source_yaml_url: https://artifacts.apis.io/relightai-net/authentication/relightai-net-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Product Photography
- E-Commerce
- MCP
- Photo Editing
---
