---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AIMusicAnalyzer.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIMusicAnalyzer.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AIMusicAnalyzer.io
provider_slug: aimusicanalyzer-io
scheme_count: 1
schemes:
- applies_to: https://aimusicanalyzer.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  docs_quote: Once you approve, it holds a token that works only for https://aimusicanalyzer.io/mcp; the token renews on its own and you can revoke it whenever you like.
  flows:
    authorizationCode:
      authorizationUrl: https://aimusicanalyzer.io/api/auth/mcp/authorize
      refreshUrl: https://aimusicanalyzer.io/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://aimusicanalyzer.io/api/auth/mcp/token
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://aimusicanalyzer.io/api/auth/mcp/register
  resource: https://aimusicanalyzer.io/mcp
  revocation_endpoint: https://aimusicanalyzer.io/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: aimusicanalyzer-io-authentication
source_filename: aimusicanalyzer-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aimusicanalyzer.io/mcp-server\n- https://aimusicanalyzer.io/.well-known/oauth-protected-resource\n- https://aimusicanalyzer.io/.well-known/oauth-authorization-server\ndocs: https://aimusicanalyzer.io/mcp-server\nsummary: The only programmatic surface is the remote MCP server at https://aimusicanalyzer.io/mcp, protected by OAuth 2.1 (authorization code + PKCE S256) with client registration by Client ID Metadata Document or dynamic registration. Tokens are audience-bound to the MCP resource and sent as a bearer header. The docs state there are no API keys.\nschemes:\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://aimusicanalyzer.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://aimusicanalyzer.io/api/auth/mcp/authorize\n      tokenUrl: https://aimusicanalyzer.io/api/auth/mcp/token\n      refreshUrl: https://aimusicanalyzer.io/api/auth/mcp/token\n      scopes: [openid, profile, email,\
  \ offline_access]\n  pkce: S256\n  registration_endpoint: https://aimusicanalyzer.io/api/auth/mcp/register\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://aimusicanalyzer.io/api/auth/mcp/revoke\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  bearer_methods: [header]\n  resource: https://aimusicanalyzer.io/mcp\n  docs_quote: Once you approve, it holds a token that works only for https://aimusicanalyzer.io/mcp; the token renews on its own and you can revoke it whenever you like.\napi_keys:\n  offered: false\n  docs_quote: 'A 401 with an sk_ key: there are no API keys on this site. Drop the header and use the OAuth sign-in.'\n  conflict: The server card at https://aimusicanalyzer.io/mcp/server-card describes the Authorization header as \"OAuth 2.1 bearer token ... or an API key from /settings/apikeys\".\n"
source_yaml_url: https://artifacts.apis.io/aimusicanalyzer-io/authentication/aimusicanalyzer-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Music
- DJ
- Audio Analysis
- Artificial Intelligence
- MCP
- Harmonic Mixing
---
