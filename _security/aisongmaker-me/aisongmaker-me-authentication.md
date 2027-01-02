---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AISongMaker.me Authentication
name_suffix: Authentication
oauth_flows: []
overview: AISongMaker.me declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AISongMaker.me
provider_slug: aisongmaker-me
scheme_count: 2
schemes:
- applies_to: https://aisongmaker.me/mcp
  audience_note: 'Docs: "The client gets a token for https://aisongmaker.me/mcp only, refreshed automatically and revocable at any time."'
  bearer_methods:
  - header
  client_registration:
    client_id_metadata_document_supported: true
    dynamic_registration_endpoint: https://aisongmaker.me/api/auth/mcp/register
  flows:
    authorizationCode:
      authorizationUrl: https://aisongmaker.me/api/auth/mcp/authorize
      refreshUrl: https://aisongmaker.me/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://aisongmaker.me/api/auth/mcp/token
  name: oauth2
  pkce: S256
  revocation_endpoint: https://aisongmaker.me/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- id_token_signing_alg:
  - RS256
  jwks_uri: https://aisongmaker.me/api/auth/mcp/jwks
  name: openIdConnect
  openIdConnectUrl: https://aisongmaker.me/.well-known/openid-configuration
  type: openIdConnect
  userinfo_endpoint: https://aisongmaker.me/api/auth/mcp/userinfo
slug: aisongmaker-me-authentication
source_filename: aisongmaker-me-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aisongmaker.me/mcp-server\n- https://aisongmaker.me/.well-known/oauth-authorization-server\n- https://aisongmaker.me/.well-known/oauth-protected-resource\ndocs: https://aisongmaker.me/mcp-server\nsummary: The only programmatic surface is the MCP server at https://aisongmaker.me/mcp, protected by OAuth 2.x authorization code with PKCE. There are no API keys (\"There are no API keys yet\"); a 401 carries a WWW-Authenticate header pointing at the protected-resource metadata.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://aisongmaker.me/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://aisongmaker.me/api/auth/mcp/authorize\n      tokenUrl: https://aisongmaker.me/api/auth/mcp/token\n      refreshUrl: https://aisongmaker.me/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  client_registration:\n    dynamic_registration_endpoint: https://aisongmaker.me/api/auth/mcp/register\n\
  \    client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  revocation_endpoint: https://aisongmaker.me/api/auth/mcp/revoke\n  bearer_methods: [header]\n  audience_note: 'Docs: \"The client gets a token for https://aisongmaker.me/mcp only, refreshed automatically and revocable at any time.\"'\n- name: openIdConnect\n  type: openIdConnect\n  openIdConnectUrl: https://aisongmaker.me/.well-known/openid-configuration\n  userinfo_endpoint: https://aisongmaker.me/api/auth/mcp/userinfo\n  jwks_uri: https://aisongmaker.me/api/auth/mcp/jwks\n  id_token_signing_alg: [RS256]\napi_keys:\n  supported: false\n  evidence: 'There are no API keys yet: every client signs in with OAuth, which works in Claude, ChatGPT, Cursor, VS Code, Codex and Windsurf.'\n"
source_yaml_url: https://artifacts.apis.io/aisongmaker-me/authentication/aisongmaker-me-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Music
- Generative AI
- Songwriting
- Lyrics
- MCP
- Audio
---
