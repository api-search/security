---
anonymous_access: false
api_key_in: []
api_specs:
- filename: translateimage-io-openapi-generated.yml
  format: yaml
  label: TranslateImage API
  slug: translateimage-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/translateimage-io/openapi/_ae-authored/translateimage-io-openapi-generated.yml
auth_types:
- http
- oauth2
description: TranslateImage exposes two authentication surfaces. The REST API (translateimage.io/api/*) authenticates with a bearer API key issued from the dashboard; the hosted MCP server (translateimage.io/api/mcp) authenticates with OAuth 2.1 (authorization code + PKCE, with DPoP, Dynamic Client Registration, refresh tokens and client-credentials) advertised at the standard /.well-known/oauth-authorization-server and /.well-known/oauth-protected-resource endpoints.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TranslateImage Authentication
name_suffix: Authentication
oauth_flows: []
overview: TranslateImage secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TranslateImage
provider_slug: translateimage-io
scheme_count: 2
schemes:
- description: 'Bearer API key in the Authorization header. Created at https://translateimage.io/dashboard/api-keys; API access requires an active paid subscription. Keys are scoped per endpoint — "Scoped API Keys: Use an API key with the permissions required by each endpoint. Requests without the required scope are rejected."'
  example: 'Authorization: Bearer YOUR_API_KEY'
  name: apiKey
  scheme: bearer
  sources:
  - https://translateimage.io/translate-api
  - https://translateimage.io/SKILL.md
  type: http
  used_by:
  - POST /api/translate (scope: translate)
  - POST /api/ocr
  - POST /api/image-to-text
  - POST /api/remove-text
- authorization_url: https://translateimage.io/api/auth/oauth2/authorize
  bearer_methods_supported:
  - header
  code_challenge_methods:
  - S256
  description: OAuth 2.1 authorization-code flow (PKCE S256) used by the hosted MCP server at https://translateimage.io/api/mcp; also supports client_credentials and refresh_token grants, Dynamic Client Registration, token introspection, token revocation, DPoP, and backchannel logout.
  dpop_signing_alg_values:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  dpop_supported: true
  end_session_endpoint: https://translateimage.io/api/auth/oauth2/end-session
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  introspection_endpoint: https://translateimage.io/api/auth/oauth2/introspect
  issuer: https://translateimage.io/api/auth
  jwks_uri: https://translateimage.io/api/auth/jwks
  name: mcpOAuth
  protected_resource: https://translateimage.io/api/mcp
  registration_endpoint: https://translateimage.io/api/auth/oauth2/register
  response_types:
  - code
  revocation_endpoint: https://translateimage.io/api/auth/oauth2/revoke
  scopes_supported:
  - openid
  - profile
  - email
  - offline_access
  sources:
  - https://translateimage.io/.well-known/oauth-authorization-server
  - https://translateimage.io/.well-known/oauth-protected-resource
  - https://translateimage.io/mcp
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  token_url: https://translateimage.io/api/auth/oauth2/token
  type: oauth2
  userinfo_url: https://translateimage.io/api/auth/oauth2/userinfo
slug: translateimage-io-authentication
source_filename: translateimage-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://translateimage.io/translate-api\ndocs: https://translateimage.io/translate-api\ndescription: >-\n  TranslateImage exposes two authentication surfaces. The REST API (translateimage.io/api/*)\n  authenticates with a bearer API key issued from the dashboard; the hosted MCP server\n  (translateimage.io/api/mcp) authenticates with OAuth 2.1 (authorization code + PKCE, with DPoP,\n  Dynamic Client Registration, refresh tokens and client-credentials) advertised at the standard\n  /.well-known/oauth-authorization-server and /.well-known/oauth-protected-resource endpoints.\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: >-\n    Bearer API key in the Authorization header. Created at\n    https://translateimage.io/dashboard/api-keys; API access requires an active paid subscription.\n    Keys are scoped per endpoint — \"Scoped API Keys: Use an API key with the\
  \ permissions required\n    by each endpoint. Requests without the required scope are rejected.\"\n  example: \"Authorization: Bearer YOUR_API_KEY\"\n  used_by:\n  - POST /api/translate (scope: translate)\n  - POST /api/ocr\n  - POST /api/image-to-text\n  - POST /api/remove-text\n  sources:\n  - https://translateimage.io/translate-api\n  - https://translateimage.io/SKILL.md\n- name: mcpOAuth\n  type: oauth2\n  description: >-\n    OAuth 2.1 authorization-code flow (PKCE S256) used by the hosted MCP server at\n    https://translateimage.io/api/mcp; also supports client_credentials and refresh_token grants,\n    Dynamic Client Registration, token introspection, token revocation, DPoP, and backchannel\n    logout.\n  issuer: https://translateimage.io/api/auth\n  protected_resource: https://translateimage.io/api/mcp\n  authorization_url: https://translateimage.io/api/auth/oauth2/authorize\n  token_url: https://translateimage.io/api/auth/oauth2/token\n  userinfo_url: https://translateimage.io/api/auth/oauth2/userinfo\n\
  \  jwks_uri: https://translateimage.io/api/auth/jwks\n  registration_endpoint: https://translateimage.io/api/auth/oauth2/register\n  introspection_endpoint: https://translateimage.io/api/auth/oauth2/introspect\n  revocation_endpoint: https://translateimage.io/api/auth/oauth2/revoke\n  end_session_endpoint: https://translateimage.io/api/auth/oauth2/end-session\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  response_types:\n  - code\n  code_challenge_methods:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  dpop_supported: true\n  dpop_signing_alg_values:\n  - EdDSA\n  - ES256\n  - ES512\n  - PS256\n  - RS256\n  scopes_supported:\n  - openid\n  - profile\n  - email\n  - offline_access\n  bearer_methods_supported:\n  - header\n  sources:\n  - https://translateimage.io/.well-known/oauth-authorization-server\n  - https://translateimage.io/.well-known/oauth-protected-resource\n\
  \  - https://translateimage.io/mcp\nerror_responses:\n- status: 401\n  meaning: Invalid or missing API key (REST) or token (MCP).\n- status: 402\n  meaning: Payment required — insufficient credits.\n- status: 429\n  meaning: Rate limit exceeded.\n"
source_yaml_url: https://artifacts.apis.io/translateimage-io/authentication/translateimage-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Image Translation
- OCR
- Text Removal
- Machine Translation
- Manga
- Localization
- Chrome Extension
- MCP
- REST API
---
