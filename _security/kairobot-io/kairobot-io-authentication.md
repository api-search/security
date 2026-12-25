---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Kairobot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kairobot declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Kairobot
provider_slug: kairobot-io
scheme_count: 2
schemes:
- applies_to: Kairobot REST API (https://kairobot.io/api/v1/)
  description: 'Create a key in Settings → Connected apps (shown once). Send it as `Authorization: Bearer kb_live_…` to `https://kairobot.io/api/v1/…`. The same scopes apply.'
  name: apiKeyBearer
  scheme: bearer
  scope_model: per-organizer key carrying the kairobot.* scopes
  token_prefix: kb_live_
  type: http
- applies_to: Kairobot MCP Server (https://kairobot.io/mcp)
  client_registration:
  - Client ID Metadata Document (an https client_id)
  - dynamic registration at /oauth/register
  description: Sign-in is OAuth 2.1 with PKCE. The organizer approves access on a Kairobot page, can narrow what the app may do, and can disconnect it any time in Settings → Connected apps.
  discovery:
    authorization_server_metadata: /.well-known/oauth-authorization-server
    protected_resource_metadata: /.well-known/oauth-protected-resource/mcp
  flows:
  - authorizationCode
  name: oauth2
  pkce: required
  scopes_ref: scopes/kairobot-io-scopes.yml
  type: oauth2
slug: kairobot-io-authentication
source_filename: kairobot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://kairobot.io/agents.md\ndocs: https://kairobot.io/agents.md\nnote: No OpenAPI is published, so nothing was derived; both schemes are read from the provider's agent access reference.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  applies_to: Kairobot REST API (https://kairobot.io/api/v1/)\n  token_prefix: kb_live_\n  description: \"Create a key in Settings → Connected apps (shown once). Send it as `Authorization: Bearer kb_live_…` to `https://kairobot.io/api/v1/…`. The same scopes apply.\"\n  scope_model: per-organizer key carrying the kairobot.* scopes\n- name: oauth2\n  type: oauth2\n  applies_to: Kairobot MCP Server (https://kairobot.io/mcp)\n  flows:\n  - authorizationCode\n  pkce: required\n  description: \"Sign-in is OAuth 2.1 with PKCE. The organizer approves access on a Kairobot page, can narrow what the app may do, and can disconnect it any time in Settings → Connected apps.\"\n  discovery:\n\
  \    protected_resource_metadata: /.well-known/oauth-protected-resource/mcp\n    authorization_server_metadata: /.well-known/oauth-authorization-server\n  client_registration:\n  - Client ID Metadata Document (an https client_id)\n  - dynamic registration at /oauth/register\n  scopes_ref: scopes/kairobot-io-scopes.yml\nwebhook_signing:\n  header: Kairobot-Signature\n  format: t=<unix>,v1=<hex>\n  algorithm: HMAC-SHA256 of \"<t>.\" + raw body with the signing secret\n  tolerance: Reject timestamps older than 5 minutes.\n"
source_yaml_url: https://artifacts.apis.io/kairobot-io/authentication/kairobot-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Scheduling
- Group Scheduling
- Calendar
- Events
- Tournaments
- MCP
- AI Assistants
---
