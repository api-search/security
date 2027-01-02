---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hibira-io-openapi-generated.yml
  format: yaml
  label: Hibira Chat API
  slug: hibira-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hibira-io/openapi/_ae-authored/hibira-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 7
method: searched
name: Hibira Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hibira declares 7 security scheme(s) across its OpenAPI definitions.
provider_name: Hibira
provider_slug: hibira-io
scheme_count: 7
schemes:
- applies_to:
  - Realtime HTTP API
  - Chat API
  - Approvals signed app calls
  description: 'Every server request carries auth_key, auth_timestamp (Unix seconds, within 600 seconds of the server clock), auth_version=1.0, body_md5 for requests with a body, and auth_signature: the hex HMAC-SHA256, keyed with the app secret, of METHOD\nPATH\nQUERY with parameters sorted by name.'
  docs: https://hibira.io/pusher-protocol
  in: query
  name: pusher-request-signature
  parameters:
  - auth_key
  - auth_timestamp
  - auth_version
  - body_md5
  - auth_signature
  type: apiKey
- applies_to:
  - Chat API (browsers and apps)
  description: Server mints a user token with POST /tokens (user_id, optional conversation_id, join, ttl 60-86400 s); the client acts as the token sub on its own conversations only.
  docs: https://hibira.io/chat-api/reference#browsers-and-apps-user-tokens
  name: chat-user-token
  scheme: bearer
  type: http
- applies_to:
  - WebSocket private, presence and encrypted channels
  description: Private and presence channel subscriptions are signed by the customer server (Pusher protocol channel auth); user authentication via pusher.signin.
  docs: https://hibira.io/pusher-protocol
  name: channel-authorization
  type: apiKey
- applies_to:
  - Approvals API at https://api.hibira.io/approvals/v1
  description: 'Workspace keys made in settings, shown once, with one of three levels: read, write, admin.'
  docs: https://hibira.io/approvals/reference#workspace-keys
  levels:
  - read
  - write
  - admin
  name: approvals-workspace-key
  type: apiKey
- applies_to:
  - Approvals workspace settings at https://hibira.io/api/v1/approvals
  description: A Hibira API token that acts as its owner.
  docs: https://hibira.io/approvals/reference
  name: hibira-api-token
  type: apiKey
- applies_to:
  - Live Chat REST API
  description: Per-key access to the Live Chat REST API (10 requests a second per key).
  docs: https://hibira.io/live-chat/features/api-and-webhooks
  name: live-chat-api-key
  type: apiKey
- applies_to:
  - MCP server https://hibira.io/mcp
  description: The MCP server is OAuth-authenticated (unauthenticated probe returns 401).
  docs: https://hibira.io/mcp-server
  name: mcp-oauth
  type: oauth2
slug: hibira-io-authentication
source_filename: hibira-io-authentication.yml
source_heading: Authentication Profile
source_url: https://hibira.io/chat-api/reference
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://hibira.io/pusher-protocol\nsources:\n- https://hibira.io/chat-api/reference\n- https://hibira.io/approvals/reference\n- https://hibira.io/live-chat/features/api-and-webhooks\n- https://hibira.io/mcp-server\ndocs: https://hibira.io/pusher-protocol\nnote: The AE-generated Chat API OpenAPI declares no securitySchemes; this profile is read from the docs.\nschemes:\n- name: pusher-request-signature\n  type: apiKey\n  in: query\n  applies_to:\n  - Realtime HTTP API\n  - Chat API\n  - Approvals signed app calls\n  description: 'Every server request carries auth_key, auth_timestamp (Unix seconds, within 600 seconds of the server clock), auth_version=1.0, body_md5 for requests with a body, and auth_signature: the\n    hex HMAC-SHA256, keyed with the app secret, of METHOD\\nPATH\\nQUERY with parameters sorted by name.'\n  parameters:\n  - auth_key\n  - auth_timestamp\n  - auth_version\n  - body_md5\n  - auth_signature\n  docs:\
  \ https://hibira.io/pusher-protocol\n- name: chat-user-token\n  type: http\n  scheme: bearer\n  applies_to:\n  - Chat API (browsers and apps)\n  description: Server mints a user token with POST /tokens (user_id, optional conversation_id, join, ttl 60-86400 s); the client acts as the token sub on its own conversations only.\n  docs: https://hibira.io/chat-api/reference#browsers-and-apps-user-tokens\n- name: channel-authorization\n  type: apiKey\n  applies_to:\n  - WebSocket private, presence and encrypted channels\n  description: Private and presence channel subscriptions are signed by the customer server (Pusher protocol channel auth); user authentication via pusher.signin.\n  docs: https://hibira.io/pusher-protocol\n- name: approvals-workspace-key\n  type: apiKey\n  applies_to:\n  - Approvals API at https://api.hibira.io/approvals/v1\n  description: 'Workspace keys made in settings, shown once, with one of three levels: read, write, admin.'\n  levels:\n  - read\n  - write\n  - admin\n\
  \  docs: https://hibira.io/approvals/reference#workspace-keys\n- name: hibira-api-token\n  type: apiKey\n  applies_to:\n  - Approvals workspace settings at https://hibira.io/api/v1/approvals\n  description: A Hibira API token that acts as its owner.\n  docs: https://hibira.io/approvals/reference\n- name: live-chat-api-key\n  type: apiKey\n  applies_to:\n  - Live Chat REST API\n  description: Per-key access to the Live Chat REST API (10 requests a second per key).\n  docs: https://hibira.io/live-chat/features/api-and-webhooks\n- name: mcp-oauth\n  type: oauth2\n  applies_to:\n  - MCP server https://hibira.io/mcp\n  description: The MCP server is OAuth-authenticated (unauthenticated probe returns 401).\n  docs: https://hibira.io/mcp-server\n"
source_yaml_url: https://artifacts.apis.io/hibira-io/authentication/hibira-io-authentication.yml
summary_line: 7 schemes
tags:
- Company
- Real-Time
- WebSocket
- Pusher Compatible
- Push Notifications
- Chat
- MCP
- Messaging
---
