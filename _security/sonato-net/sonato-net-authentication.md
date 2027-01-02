---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sonato.net Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sonato.net declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sonato.net
provider_slug: sonato-net
scheme_count: 1
schemes:
- applies_to: https://sonato.net/mcp
  authorization_url: https://sonato.net/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence: https://sonato.net/.well-known/oauth-authorization-server (200, application/json)
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: Sonato.net OAuth (MCP)
  pkce: S256
  registration_endpoint: https://sonato.net/api/auth/mcp/register
  revocation_endpoint: https://sonato.net/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_url: https://sonato.net/api/auth/mcp/token
  type: oauth2
slug: sonato-net-authentication
source_filename: sonato-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://sonato.net/mcp-server\ndocs: https://sonato.net/mcp-server\nname: Sonato.net authentication\nschemes:\n- type: oauth2\n  name: Sonato.net OAuth (MCP)\n  applies_to: https://sonato.net/mcp\n  flows:\n  - authorization_code\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_url: https://sonato.net/api/auth/mcp/authorize\n  token_url: https://sonato.net/api/auth/mcp/token\n  registration_endpoint: https://sonato.net/api/auth/mcp/register\n  revocation_endpoint: https://sonato.net/api/auth/mcp/revoke\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  bearer_methods:\n  - header\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  evidence: https://sonato.net/.well-known/oauth-authorization-server (200, application/json)\napi_keys:\n  offered: false\n  quote: API keys are not offered\
  \ yet. Every client authorises through OAuth\nnotes:\n- 'Token is audience-bound: \"Its token only works on https://sonato.net/mcp, refreshes itself, and you can revoke\n  it at any time.\"'\n- A key starting sk_ is rejected with 401 per the troubleshooting section.\n- 'Discrepancy: the MCP server card (https://sonato.net/mcp/server-card, 200) describes the Authorization header\n  as \"OAuth 2.1 bearer token ... or an API key from /settings/apikeys\", while the MCP docs page says API keys are\n  not offered yet. Recorded as found; not called.'\n"
source_yaml_url: https://artifacts.apis.io/sonato-net/authentication/sonato-net-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Music
- Sheet Music
- Music Notation
- Generative AI
- MCP
- OAuth
---
