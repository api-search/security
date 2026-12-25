---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Formule Authentication
name_suffix: Authentication
oauth_flows: []
overview: Formule declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Formule
provider_slug: formule-io
scheme_count: 2
schemes:
- consent_host: app.formule.io
  description: '"Standard OAuth 2.1 with PKCE. Your client discovers the authorization server from the protected-resource metadata, sends you to Formule to approve the connection, and receives a token." Scope is `email`; "Read versus write is decided by your role and by tool annotations, not by scopes."'
  discovery: https://mcp.formule.io/.well-known/oauth-protected-resource
  docs: https://docs.formule.io/developers/mcp/
  flow: authorizationCode
  name: oauth2
  pkce: required
  redirect_uri_matching: exact (the docs give this as the reason Claude Code, which uses a changing loopback port, is not supported)
  scopes:
  - email
  type: oauth2
  unauthenticated_response: 401 with a WWW-Authenticate header pointing at the protected-resource metadata
  version: OAuth 2.1
- audience: first-party only (Really on WhatsApp)
  description: '"Really on WhatsApp is a trusted server. It holds a platform key and, with each call, a signed identity for the chat it is serving. The server verifies the signature, resolves it to the linked Formule user, and proceeds as that user." Not available to third parties; header names are not published.'
  docs: https://docs.formule.io/developers/mcp/
  name: platformKeySignedIdentity
  type: apiKey
slug: formule-io-authentication
source_filename: formule-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.formule.io/developers/mcp/\ndocs: https://docs.formule.io/developers/mcp/\nsummary: >-\n  Formule publishes no OpenAPI. Its only developer surface, the remote MCP server at https://mcp.formule.io,\n  documents two ways in: OAuth 2.1 with PKCE for interactive clients (Claude.ai, Claude Desktop, ChatGPT,\n  MCP Inspector), discovered from RFC 9728 protected-resource metadata, and a platform key plus signed chat\n  identity used only by Formule's own trusted WhatsApp server (Really). Every call runs as a real Formule user\n  under row-level security; read versus write is decided by role, not by scope.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: required\n  version: OAuth 2.1\n  scopes:\n  - email\n  discovery: https://mcp.formule.io/.well-known/oauth-protected-resource\n  consent_host: app.formule.io\n  description: >-\n    \"Standard OAuth 2.1 with PKCE. Your client discovers the\
  \ authorization server from the protected-resource\n    metadata, sends you to Formule to approve the connection, and receives a token.\" Scope is `email`;\n    \"Read versus write is decided by your role and by tool annotations, not by scopes.\"\n  unauthenticated_response: 401 with a WWW-Authenticate header pointing at the protected-resource metadata\n  redirect_uri_matching: exact (the docs give this as the reason Claude Code, which uses a changing loopback port, is not supported)\n  docs: https://docs.formule.io/developers/mcp/\n- name: platformKeySignedIdentity\n  type: apiKey\n  audience: first-party only (Really on WhatsApp)\n  description: >-\n    \"Really on WhatsApp is a trusted server. It holds a platform key and, with each call, a signed identity for\n    the chat it is serving. The server verifies the signature, resolves it to the linked Formule user, and proceeds\n    as that user.\" Not available to third parties; header names are not published.\n  docs: https://docs.formule.io/developers/mcp/\n"
source_yaml_url: https://artifacts.apis.io/formule-io/authentication/formule-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Real Estate
- CRM
- Artificial Intelligence
- Lead Management
- WhatsApp
- MCP
- PropTech
---
