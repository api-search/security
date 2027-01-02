---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: litetile Authentication
name_suffix: Authentication
oauth_flows: []
overview: litetile declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: litetile
provider_slug: litetile-io
scheme_count: 2
schemes:
- authorization_url: https://app.litetile.io/oauth/authorize
  evidence: https://app.litetile.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: litetile OAuth sign-in
  note: You sign in, tick up to 50 sites (or All my sites) and optionally allow custom code and embeds. A connection not used for 30 days ends.
  pkce: S256
  registration_url: https://app.litetile.io/api/oauth/register
  revocation_url: https://app.litetile.io/api/oauth/revoke
  scopes:
  - edit
  - code
  token_endpoint_auth_methods:
  - none
  token_url: https://app.litetile.io/api/oauth/token
  type: oauth2
- evidence: https://www.litetile.io/docs/ai/connect-your-own-assistant
  header: Authorization
  in: header
  name: Site token
  note: Created per site in Settings > AI > Tokens; shown once; up to 5 tokens per site; revocable at once.
  scheme: bearer
  type: http
slug: litetile-io-authentication
source_filename: litetile-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.litetile.io/docs/ai/connect-by-signing-in\n- https://www.litetile.io/docs/ai/connect-your-own-assistant\n- https://app.litetile.io/.well-known/oauth-protected-resource\n- https://app.litetile.io/.well-known/oauth-authorization-server\ndocs: https://www.litetile.io/docs/ai/connect-by-signing-in\nsummary: The only programmatic surface is the remote MCP server at https://app.litetile.io/api/mcp. Assistants connect by OAuth sign-in (authorization code with PKCE S256, public clients, dynamic client registration, refresh tokens) or with a per-site bearer token created in Settings > AI.\nschemes:\n- name: litetile OAuth sign-in\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://app.litetile.io/oauth/authorize\n  token_url: https://app.litetile.io/api/oauth/token\n  registration_url: https://app.litetile.io/api/oauth/register\n  revocation_url: https://app.litetile.io/api/oauth/revoke\n\
  \  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - edit\n  - code\n  evidence: https://app.litetile.io/.well-known/oauth-authorization-server\n  note: You sign in, tick up to 50 sites (or All my sites) and optionally allow custom code and embeds. A connection not used for 30 days ends.\n- name: Site token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  evidence: https://www.litetile.io/docs/ai/connect-your-own-assistant\n  note: Created per site in Settings > AI > Tokens; shown once; up to 5 tokens per site; revocable at once.\n"
source_yaml_url: https://artifacts.apis.io/litetile-io/authentication/litetile-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Website Builder
- MCP
- AI Assistant
- Small Business
- No-Code
- OAuth
---
