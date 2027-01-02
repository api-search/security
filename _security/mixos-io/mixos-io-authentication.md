---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mixos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mixos declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mixos
provider_slug: mixos-io
scheme_count: 1
schemes:
- applies_to: https://www.mixos.io/api/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://www.mixos.io/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://www.mixos.io/api/oauth/authorize
      refreshUrl: https://www.mixos.io/api/oauth/token
      scopes:
      - studio:read
      - studio:write
      - studio:generate
      - profile:read
      - offline_access
      tokenUrl: https://www.mixos.io/api/oauth/token
  name: Mixos OAuth (MCP connector)
  pkce: S256
  revocation_endpoint: https://www.mixos.io/api/oauth/revoke
  revocation_ui: Account → Connected apps lists every client with access; disconnecting kills every token immediately.
  token_endpoint_auth_methods:
  - none
  token_lifetimes:
    quote: An access token lasts one hour and a refresh token 90 days.
    source: https://www.mixos.io/privacy
  type: oauth2
slug: mixos-io-authentication
source_filename: mixos-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.mixos.io/.well-known/oauth-authorization-server\n- https://www.mixos.io/.well-known/oauth-protected-resource\n- https://www.mixos.io/claude\n- https://www.mixos.io/privacy\ndocs: https://www.mixos.io/connect\nsummary: >-\n  The Mixos Studio MCP connector uses standard OAuth 2.0 authorization code with PKCE (S256), dynamic client\n  registration and public clients (token_endpoint_auth_methods_supported: none). Tokens are bearer tokens in the\n  Authorization header. No API keys are issued for the connector (\"No API key\").\nschemes:\n- type: oauth2\n  name: Mixos OAuth (MCP connector)\n  applies_to: https://www.mixos.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.mixos.io/api/oauth/authorize\n      tokenUrl: https://www.mixos.io/api/oauth/token\n      refreshUrl: https://www.mixos.io/api/oauth/token\n      scopes: [studio:read, studio:write, studio:generate, profile:read, offline_access]\n\
  \  pkce: S256\n  dynamic_client_registration: https://www.mixos.io/api/oauth/register\n  revocation_endpoint: https://www.mixos.io/api/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  token_lifetimes:\n    quote: An access token lasts one hour and a refresh token 90 days.\n    source: https://www.mixos.io/privacy\n  revocation_ui: Account → Connected apps lists every client with access; disconnecting kills every token immediately.\n"
source_yaml_url: https://artifacts.apis.io/mixos-io/authentication/mixos-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- 3D Modeling
- Animation
- Texturing
- MCP
- Creative Tools
- Generative AI
- OAuth
---
