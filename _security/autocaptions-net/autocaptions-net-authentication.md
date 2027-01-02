---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autocaptions-net-openapi-generated.yml
  format: yaml
  label: Auto Captions API
  slug: autocaptions-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autocaptions-net/openapi/_ae-authored/autocaptions-net-openapi-generated.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Auto Captions Authentication
name_suffix: Authentication
oauth_flows: []
overview: Auto Captions secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Auto Captions
provider_slug: autocaptions-net
scheme_count: 2
schemes:
- bearerFormat: api-key
  description: 'HTTP Bearer authentication. API keys are created at Settings -> API keys, start with the prefix `sk_` and are shown only once. Sent on every request as `Authorization: Bearer sk_...`. The same key works for the REST API and the MCP server; headless agents use it instead of OAuth sign-in.'
  docs: https://autocaptions.net/docs
  issuance: https://autocaptions.net/settings/apikeys
  name: bearerAuth
  revocation: On the same Settings -> API keys page the key was issued from.
  scheme: bearer
  type: http
- authorization_server_metadata: https://autocaptions.net/.well-known/oauth-authorization-server
  authorization_servers:
  - https://autocaptions.net
  client_id_metadata_document: true
  code_challenge_methods_supported:
  - S256
  description: OAuth 2.1-style browser sign-in used by MCP clients (Claude, Claude Code, ChatGPT, Codex, Cursor, VS Code, Windsurf). The server returns a 401 pointing at the protected-resource metadata; the client registers with the authorization server via dynamic registration or a Client ID Metadata Document, opens a PKCE sign-in page on Auto Captions, and gets a token scoped to https://autocaptions.net/mcp only.
  docs: https://autocaptions.net/mcp-server
  dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://autocaptions.net/api/auth/mcp/authorize
      refreshUrl: https://autocaptions.net/api/auth/mcp/token
      scopes:
        email: Email and email_verified claims on the ID token.
        offline_access: Issue a refresh_token for background refresh.
        openid: Issue an ID token identifying the Auto Captions user.
        profile: Profile claims (display name) on the ID token.
      tokenUrl: https://autocaptions.net/api/auth/mcp/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  id_token_signing_alg_values_supported:
  - RS256
  jwks_uri: https://autocaptions.net/api/auth/mcp/jwks
  name: mcpOAuth
  pkce: true
  protected_resource: https://autocaptions.net/mcp
  protected_resource_metadata: https://autocaptions.net/.well-known/oauth-protected-resource
  response_types_supported:
  - code
  revocation_endpoint: https://autocaptions.net/api/auth/mcp/revoke
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
  userinfo_endpoint: https://autocaptions.net/api/auth/mcp/userinfo
slug: autocaptions-net-authentication
source_filename: autocaptions-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://autocaptions.net/docs\n- https://autocaptions.net/mcp-server\n- https://autocaptions.net/.well-known/oauth-protected-resource\n- https://autocaptions.net/.well-known/oauth-authorization-server\ndocs: https://autocaptions.net/docs\nsummary:\n  types:\n  - http\n  - oauth2\n  key_prefix: sk_\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: api-key\n  description: >-\n    HTTP Bearer authentication. API keys are created at Settings -> API keys, start with\n    the prefix `sk_` and are shown only once. Sent on every request as\n    `Authorization: Bearer sk_...`. The same key works for the REST API and the MCP\n    server; headless agents use it instead of OAuth sign-in.\n  issuance: https://autocaptions.net/settings/apikeys\n  revocation: On the same Settings -> API keys page the key was issued from.\n  docs: https://autocaptions.net/docs\n- name: mcpOAuth\n  type: oauth2\n  description:\
  \ >-\n    OAuth 2.1-style browser sign-in used by MCP clients (Claude, Claude Code, ChatGPT,\n    Codex, Cursor, VS Code, Windsurf). The server returns a 401 pointing at the\n    protected-resource metadata; the client registers with the authorization server via\n    dynamic registration or a Client ID Metadata Document, opens a PKCE sign-in page on\n    Auto Captions, and gets a token scoped to https://autocaptions.net/mcp only.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://autocaptions.net/api/auth/mcp/authorize\n      tokenUrl: https://autocaptions.net/api/auth/mcp/token\n      refreshUrl: https://autocaptions.net/api/auth/mcp/token\n      scopes:\n        openid: Issue an ID token identifying the Auto Captions user.\n        profile: Profile claims (display name) on the ID token.\n        email: Email and email_verified claims on the ID token.\n        offline_access: Issue a refresh_token for background refresh.\n  pkce: true\n  code_challenge_methods_supported:\n\
  \  - S256\n  dynamic_client_registration: true\n  client_id_metadata_document: true\n  response_types_supported:\n  - code\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods_supported:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  id_token_signing_alg_values_supported:\n  - RS256\n  authorization_servers:\n  - https://autocaptions.net\n  protected_resource: https://autocaptions.net/mcp\n  protected_resource_metadata: https://autocaptions.net/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://autocaptions.net/.well-known/oauth-authorization-server\n  revocation_endpoint: https://autocaptions.net/api/auth/mcp/revoke\n  userinfo_endpoint: https://autocaptions.net/api/auth/mcp/userinfo\n  jwks_uri: https://autocaptions.net/api/auth/mcp/jwks\n  docs: https://autocaptions.net/mcp-server\nnotes:\n- One account and one credit balance back the studio UI, the REST API and the MCP server.\n- Keys are stored\
  \ only as hashes; the full key is shown once.\n- API keys and OAuth-issued tokens both \"spend your credits\" per the docs, so each key is sensitive.\n"
source_yaml_url: https://artifacts.apis.io/autocaptions-net/authentication/autocaptions-net-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Video
- Captions
- Subtitles
- Transcription
- Speech-to-Text
- SRT
- Video Editing
- MCP
---
