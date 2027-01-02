---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Relight Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relight declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Relight
provider_slug: relight-art
scheme_count: 2
schemes:
- authorization_url: https://relight.art/api/auth/mcp/authorize
  flow: authorizationCode
  name: oauth2
  note: '"The assistant receives a token that only works on https://relight.art/mcp; it refreshes itself and you can revoke it whenever you like."'
  pkce: S256
  registration:
  - client_id_metadata_document
  - dynamic_client_registration (https://relight.art/api/auth/mcp/register)
  revocation_url: https://relight.art/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_audience: https://relight.art/mcp
  token_url: https://relight.art/api/auth/mcp/token
  type: oauth2
- header: Authorization
  in: header
  issued_at: Settings -> API keys (/settings/apikeys)
  name: apiKey
  note: '"For scripts or agents without a browser, send a key from Settings → API keys as a bearer header in place of OAuth. Softbox, Golden Hour and the team plans include API keys." A key on a plan without API access returns 403.'
  plans:
  - Softbox
  - Golden Hour
  - Key Light
  - Rim Light
  scheme: bearer
  type: http
slug: relight-art-authentication
source_filename: relight-art-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://relight.art/mcp-server.md\n- https://relight.art/.well-known/oauth-authorization-server\n- https://relight.art/.well-known/oauth-protected-resource\ndocs: https://relight.art/mcp-server\nsummary: The Relight MCP server accepts an OAuth 2.1 bearer token (authorization code + PKCE, discovered via RFC\n  9728 protected-resource metadata) or an API key from Settings -> API keys sent as a bearer header on plans that\n  include API access.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://relight.art/api/auth/mcp/authorize\n  token_url: https://relight.art/api/auth/mcp/token\n  registration:\n  - client_id_metadata_document\n  - dynamic_client_registration (https://relight.art/api/auth/mcp/register)\n  revocation_url: https://relight.art/api/auth/mcp/revoke\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  token_audience: https://relight.art/mcp\n\
  \  note: '\"The assistant receives a token that only works on https://relight.art/mcp; it refreshes itself and you\n    can revoke it whenever you like.\"'\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  issued_at: Settings -> API keys (/settings/apikeys)\n  plans:\n  - Softbox\n  - Golden Hour\n  - Key Light\n  - Rim Light\n  note: '\"For scripts or agents without a browser, send a key from Settings → API keys as a bearer header in place\n    of OAuth. Softbox, Golden Hour and the team plans include API keys.\" A key on a plan without API access returns\n    403.'\n"
source_yaml_url: https://artifacts.apis.io/relight-art/authentication/relight-art-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Image Editing
- Photo Relighting
- Generative AI
- MCP
- Photography
---
