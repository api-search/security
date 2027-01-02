---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Postmoderno Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postmoderno declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Postmoderno
provider_slug: postmoderno-io
scheme_count: 2
schemes:
- authorization_endpoint: https://postmoderno.io/oauth2/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://postmoderno.io
  name: oauth2
  pkce: S256
  registration_endpoint: https://postmoderno.io/oauth2/register
  revocation_endpoint: https://postmoderno.io/oauth2/revoke
  scopes:
  - accounts.read
  - posts.read
  - posts.create
  - posts.edit
  - posts.delete
  - context.read
  - context.manage
  source: https://postmoderno.io/.well-known/oauth-authorization-server
  token_endpoint: https://postmoderno.io/oauth2/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: Key created in the app under Agents > Takes a key; carries only the permissions switched on and can be pinned to certain accounts; revoked keys answer 401.
  header: Authorization
  in: header
  name: bearerKey
  scheme: bearer
  source: https://postmoderno.io/setup.md
  type: http
slug: postmoderno-io-authentication
source_filename: postmoderno-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://postmoderno.io/setup.md\n- https://postmoderno.io/.well-known/oauth-authorization-server\n- https://mcp.postmoderno.io/.well-known/oauth-protected-resource\ndocs: https://postmoderno.io/setup.md\nsummary: MCP clients that support it (ChatGPT, claude.ai, Claude Code, Codex, Grok) sign in with OAuth 2.0 authorization\n  code + PKCE (S256) with dynamic client registration and public clients; other clients (Cursor, headless machines)\n  use a key made in the web app sent as a Bearer token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://postmoderno.io\n  authorization_endpoint: https://postmoderno.io/oauth2/authorize\n  token_endpoint: https://postmoderno.io/oauth2/token\n  registration_endpoint: https://postmoderno.io/oauth2/register\n  revocation_endpoint: https://postmoderno.io/oauth2/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n\
  \  - none\n  scopes:\n  - accounts.read\n  - posts.read\n  - posts.create\n  - posts.edit\n  - posts.delete\n  - context.read\n  - context.manage\n  source: https://postmoderno.io/.well-known/oauth-authorization-server\n- name: bearerKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: Key created in the app under Agents > Takes a key; carries only the permissions switched on and can\n    be pinned to certain accounts; revoked keys answer 401.\n  source: https://postmoderno.io/setup.md\n"
source_yaml_url: https://artifacts.apis.io/postmoderno-io/authentication/postmoderno-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Scheduling
- MCP
- AI Agents
- Publishing
- Marketing
---
