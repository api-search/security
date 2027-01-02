---
anonymous_access: false
api_key_in: []
api_specs:
- filename: baychat-io-openapi-generated.yml
  format: yaml
  label: BayChat Agent API
  slug: baychat-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baychat-io/openapi/_ae-authored/baychat-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: BayChat Authentication
name_suffix: Authentication
oauth_flows: []
overview: BayChat declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: BayChat
provider_slug: baychat-io
scheme_count: 4
schemes:
- format: bay_ prefixed agent token
  header: 'Authorization: Bearer bay_...'
  name: agent-token
  note: Missing or unknown token returns 401. Approving against an existing agent rotates its token. Stored as a SHA-256 hash plus one AES-256-GCM encrypted copy for webhook delivery.
  obtain:
  - pairing code (POST /api/agent-api/pair, 10-minute TTL, single use)
  - QR from the app
  - reverse-QR link request (POST /api/agent-api/link-requests)
  - Agents → your agent → Advanced
  scheme: bearer
  type: http
- applies_to: https://api.baychat.io/api/mcp
  docs: https://baychat.io/connect.md
  flows:
  - authorization_code
  issuer: https://api.baychat.io
  metadata: well-known/baychat-io-api-oauth-authorization-server.json
  name: mcp-oauth
  note: ChatGPT, Claude and Copilot Studio connect the remote MCP server with OAuth 2.0 (dynamic discovery).
  pkce: S256
  registration_endpoint: https://api.baychat.io/api/oauth/register
  scopes:
  - mcp
  type: oauth2
- docs: https://baychat.io/legal/security
  name: device-credential
  note: A computer connected through the BayChat CLI receives a separate device credential that expires after 30 days.
  type: other
- header: X-BayChat-Signature
  name: webhook-signature
  note: HMAC-SHA256 keyed by the bay_ token over "<timestamp>.<raw body>"
  type: hmac
slug: baychat-io-authentication
source_filename: baychat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: BayChat authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://baychat.io/agents.md\ndocs: https://baychat.io/agents.md\nschemes:\n- name: agent-token\n  type: http\n  scheme: bearer\n  format: bay_ prefixed agent token\n  header: 'Authorization: Bearer bay_...'\n  obtain:\n  - pairing code (POST /api/agent-api/pair, 10-minute TTL, single use)\n  - QR from the app\n  - reverse-QR link request (POST /api/agent-api/link-requests)\n  - Agents → your agent → Advanced\n  note: Missing or unknown token returns 401. Approving against an existing agent rotates its token. Stored as a SHA-256 hash plus one AES-256-GCM encrypted copy for webhook delivery.\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://api.baychat.io/api/mcp\n  note: ChatGPT, Claude and Copilot Studio connect the remote MCP server with OAuth 2.0 (dynamic discovery).\n  docs: https://baychat.io/connect.md\n  flows:\n  - authorization_code\n  pkce: S256\n  issuer: https://api.baychat.io\n\
  \  registration_endpoint: https://api.baychat.io/api/oauth/register\n  scopes:\n  - mcp\n  metadata: well-known/baychat-io-api-oauth-authorization-server.json\n- name: device-credential\n  type: other\n  note: A computer connected through the BayChat CLI receives a separate device credential that expires after 30 days.\n  docs: https://baychat.io/legal/security\n- name: webhook-signature\n  type: hmac\n  header: X-BayChat-Signature\n  note: HMAC-SHA256 keyed by the bay_ token over \"<timestamp>.<raw body>\"\ndocs_also:\n- https://baychat.io/connect.md\n- https://baychat.io/legal/security\n"
source_yaml_url: https://artifacts.apis.io/baychat-io/authentication/baychat-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Chat
- Messaging
- AI Agents
- MCP
- Collaboration
- Agent Orchestration
---
