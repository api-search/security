---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usecircles-app-connect-api-openapi.yml
  format: yaml
  label: Circles Connect API
  slug: usecircles-app-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-connect-api-openapi.yml
- filename: usecircles-app-media-api-openapi.yml
  format: yaml
  label: Circles Media API
  slug: usecircles-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-media-api-openapi.yml
- filename: usecircles-app-reads-api-openapi.yml
  format: yaml
  label: Circles Reads API
  slug: usecircles-app-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-reads-api-openapi.yml
- filename: usecircles-app-targets-api-openapi.yml
  format: yaml
  label: Circles Targets API
  slug: usecircles-app-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-targets-api-openapi.yml
- filename: usecircles-app-writes-api-openapi.yml
  format: yaml
  label: Circles Writes API
  slug: usecircles-app-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-writes-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Circles Authentication
name_suffix: Authentication
oauth_flows: []
overview: Circles declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Circles
provider_slug: usecircles-app
scheme_count: 3
schemes:
- description: 'A key the person creates on the Agents page in Circles (New token). Prefix `circ_`. Sent as `Authorization: Bearer <key>` on every request. The same scoped MCP bearer also works. No cookies, no browser session.'
  id: bearerToken
  refreshable: false
  scheme: bearer
  storage: hashed; token is shown once on creation
  token_lifetime:
  - no limit (default)
  - 90 days
  - 1 year
  token_prefix: circ_
  type: http
- access_token_lifetime: 1 hour
  client_authentication: none (public clients only; no client secrets)
  description: OAuth 2.1 with PKCE (S256), used by MCP clients that connect by address (Claude, ChatGPT, Grok Build / Cursor). Consent is on Circles' own page; the client receives only what the person leaves ticked.
  dynamic_client_registration: true
  endpoints:
    authorization: https://app.usecircles.app/oauth/authorize
    registration: https://app.usecircles.app/oauth/register
    revocation: https://app.usecircles.app/oauth/revoke
    token: https://app.usecircles.app/oauth/token
  flows:
  - authorization_code
  - refresh_token
  id: oauth2
  metadata:
    authorization_server: https://app.usecircles.app/.well-known/oauth-authorization-server
    protected_resource: https://app.usecircles.app/.well-known/oauth-protected-resource
  pkce: required (S256 only)
  redirect_uris:
    allow: https (anywhere); http on localhost, 127.0.0.1 or [::1]
    deny: custom schemes
  refresh_token_lifetime: 30 days, rotated on every use, with reuse detection
  scopes:
  - chats:read
  - media:read
  - chats:send
  type: oauth2
  version: '2.1'
  www_authenticate_on_401: Bearer resource_metadata=... (RFC 9728, pointing at the protected-resource metadata)
- description: A `circ_code_...` one-time code (used by Instinct). Exchanged at `POST /api/v1/connect/exchange` with body `{"code":"..."}` and no Authorization header - the only call with no Authorization. Single use, 1-hour lifetime, 10 tries per minute per address; the code itself opens nothing before exchange.
  endpoint: https://app.usecircles.app/api/v1/connect/exchange
  id: oneTimeConnectCode
  type: other
slug: usecircles-app-authentication
source_filename: usecircles-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Circles authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://usecircles.app/en/api-mcp-docs\ndocs: https://usecircles.app/en/api-mcp-docs\nschemes:\n- id: bearerToken\n  type: http\n  scheme: bearer\n  description: 'A key the person creates on the Agents page in Circles (New token).\n    Prefix `circ_`. Sent as `Authorization: Bearer <key>` on every request. The same\n    scoped MCP bearer also works. No cookies, no browser session.'\n  token_prefix: circ_\n  token_lifetime:\n  - no limit (default)\n  - 90 days\n  - 1 year\n  refreshable: false\n  storage: hashed; token is shown once on creation\n- id: oauth2\n  type: oauth2\n  version: '2.1'\n  description: OAuth 2.1 with PKCE (S256), used by MCP clients that connect by address\n    (Claude, ChatGPT, Grok Build / Cursor). Consent is on Circles' own page; the client\n    receives only what the person leaves ticked.\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: required (S256 only)\n\
  \  client_authentication: none (public clients only; no client secrets)\n  dynamic_client_registration: true\n  endpoints:\n    authorization: https://app.usecircles.app/oauth/authorize\n    token: https://app.usecircles.app/oauth/token\n    registration: https://app.usecircles.app/oauth/register\n    revocation: https://app.usecircles.app/oauth/revoke\n  metadata:\n    protected_resource: https://app.usecircles.app/.well-known/oauth-protected-resource\n    authorization_server: https://app.usecircles.app/.well-known/oauth-authorization-server\n  access_token_lifetime: 1 hour\n  refresh_token_lifetime: 30 days, rotated on every use, with reuse detection\n  redirect_uris:\n    allow: https (anywhere); http on localhost, 127.0.0.1 or [::1]\n    deny: custom schemes\n  scopes:\n  - chats:read\n  - media:read\n  - chats:send\n  www_authenticate_on_401: 'Bearer resource_metadata=... (RFC 9728, pointing at the\n    protected-resource metadata)'\n- id: oneTimeConnectCode\n  type: other\n  description:\
  \ 'A `circ_code_...` one-time code (used by Instinct). Exchanged at `POST\n    /api/v1/connect/exchange` with body `{\"code\":\"...\"}` and no Authorization header\n    - the only call with no Authorization. Single use, 1-hour lifetime, 10 tries per\n    minute per address; the code itself opens nothing before exchange.'\n  endpoint: https://app.usecircles.app/api/v1/connect/exchange\nrevocation:\n  description: Disconnect on the Agents page revokes OAuth grants and minted tokens\n    alike, at once. OAuth clients may also call the revocation endpoint.\nnotes:\n- Scope narrows; it never widens. A token holding every scope still reaches only\n  the chats the person left open, because chat levels are re-read on every call.\n- 'Version 2.0.0 (2026-10-27) removed browser agents: no browser session or cookie\n  is accepted on the HTTP API.'\n"
source_yaml_url: https://artifacts.apis.io/usecircles-app/authentication/usecircles-app-authentication.yml
summary_line: 3 schemes
tags:
- WhatsApp
- Messaging
- AI Assistant
- MCP
- OAuth
- Chat
- Voice Transcription
- Personal Messaging
- Remote MCP Server
---
