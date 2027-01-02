---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AIMusicGen.pro Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIMusicGen.pro declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AIMusicGen.pro
provider_slug: aimusicgen-pro
scheme_count: 1
schemes:
- authorization_endpoint: https://aimusicgen.pro/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_registration:
  - client-id-metadata-document
  - dynamic-client-registration
  evidence: https://aimusicgen.pro/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  issuer: https://aimusicgen.pro
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://aimusicgen.pro/.well-known/oauth-protected-resource
  registration_endpoint: https://aimusicgen.pro/api/auth/mcp/register
  revocation_endpoint: https://aimusicgen.pro/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://aimusicgen.pro/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: aimusicgen-pro-authentication
source_filename: aimusicgen-pro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aimusicgen.pro/mcp-server\ndocs: https://aimusicgen.pro/mcp-server\nsummary: >-\n  The only programmatic surface is the remote MCP server at https://aimusicgen.pro/mcp, protected by\n  OAuth 2.1 (authorization code + PKCE S256, refresh tokens). The provider states that no API keys exist.\n  Tokens are audience-bound to https://aimusicgen.pro/mcp and revocable.\nschemes:\n  - name: oauth2\n    type: oauth2\n    flows: [authorization_code, refresh_token]\n    pkce: S256\n    issuer: https://aimusicgen.pro\n    authorization_endpoint: https://aimusicgen.pro/api/auth/mcp/authorize\n    token_endpoint: https://aimusicgen.pro/api/auth/mcp/token\n    registration_endpoint: https://aimusicgen.pro/api/auth/mcp/register\n    revocation_endpoint: https://aimusicgen.pro/api/auth/mcp/revoke\n    client_registration: [client-id-metadata-document, dynamic-client-registration]\n    token_endpoint_auth_methods: [client_secret_basic,\
  \ client_secret_post, none]\n    scopes: [openid, profile, email, offline_access]\n    bearer_methods: [header]\n    evidence: https://aimusicgen.pro/.well-known/oauth-authorization-server\n    protected_resource_metadata: https://aimusicgen.pro/.well-known/oauth-protected-resource\napi_keys:\n  supported: false\n  quote: \"No API keys exist for now. Every client, including Claude, ChatGPT, Cursor, VS Code, Codex and Windsurf, connects by logging in through OAuth.\"\n"
source_yaml_url: https://artifacts.apis.io/aimusicgen-pro/authentication/aimusicgen-pro-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Music
- Audio
- Video
- Generative AI
- MCP
---
