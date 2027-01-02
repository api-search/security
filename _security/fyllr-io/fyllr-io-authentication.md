---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Fyllr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fyllr declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Fyllr
provider_slug: fyllr-io
scheme_count: 4
schemes:
- applies_to: MCP server (Claude custom connectors)
  authorization_endpoint: https://fyllr.io/connect
  flow: authorizationCode
  name: oauth2
  note: Claude sends you to Fyllr to sign in, and an owner or admin approves it. The connection shows up in Settings as an API key named after the client.
  pkce: S256
  registration_endpoint: https://api.fyllr.io/oauth/register
  scopes:
  - calls
  token_endpoint: https://api.fyllr.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: MCP server (Claude Code and other clients)
  header: Authorization
  name: bearer-api-key
  note: Create an API key in Settings and pass it as a bearer token. Keys are shown once and stored only as a hash. Revoke it in Settings and it stops working at once.
  scheme: bearer
  type: http
- applies_to: Agent trigger URLs (Webhooks in)
  headers:
  - X-Fyllr-Timestamp
  - X-Fyllr-Signature
  in: header
  name: webhook-hmac-inbound
  note: 'X-Fyllr-Signature: sha256=<hex>, an HMAC-SHA256 of timestamp.body with the URL secret; requests older than 5 minutes are refused and each signature works once.'
  type: apiKey
- applies_to: Call-result webhooks Fyllr sends
  header: X-Call-Signature
  name: webhook-hmac-outbound
  note: sha256=<hex>, an HMAC-SHA256 of the raw body with that destination's own secret (whsec_...).
  type: signature
slug: fyllr-io-authentication
source_filename: fyllr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://fyllr.io/developers\n- https://api.fyllr.io/.well-known/oauth-authorization-server\ndocs: https://fyllr.io/developers\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_endpoint: https://fyllr.io/connect\n  token_endpoint: https://api.fyllr.io/oauth/token\n  registration_endpoint: https://api.fyllr.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - calls\n  applies_to: MCP server (Claude custom connectors)\n  note: Claude sends you to Fyllr to sign in, and an owner or admin approves it. The connection shows up in Settings as an API key named after the client.\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  header: Authorization\n  applies_to: MCP server (Claude Code and other clients)\n  note: Create an API key in Settings and pass it as a bearer token. Keys are shown once and stored only as a hash. Revoke it in Settings and it stops\
  \ working at once.\n- name: webhook-hmac-inbound\n  type: apiKey\n  in: header\n  headers:\n  - X-Fyllr-Timestamp\n  - X-Fyllr-Signature\n  applies_to: Agent trigger URLs (Webhooks in)\n  note: 'X-Fyllr-Signature: sha256=<hex>, an HMAC-SHA256 of timestamp.body with the URL secret; requests older than 5 minutes are refused and each signature works once.'\n- name: webhook-hmac-outbound\n  type: signature\n  header: X-Call-Signature\n  applies_to: Call-result webhooks Fyllr sends\n  note: sha256=<hex>, an HMAC-SHA256 of the raw body with that destination's own secret (whsec_...).\nsummary: OAuth 2.0 authorization code with PKCE and dynamic client registration for MCP connectors, bearer API keys for other MCP clients, HMAC-SHA256 signatures on webhooks in both directions.\n"
source_yaml_url: https://artifacts.apis.io/fyllr-io/authentication/fyllr-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Phone Agents
- Voice AI
- MCP
- Telephony
- Dental
- Insurance Verification
- Webhook
- Healthcare
---
