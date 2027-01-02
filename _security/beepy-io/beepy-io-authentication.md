---
anonymous_access: false
api_key_in: []
api_specs:
- filename: beepy-io-asks-api-openapi.yml
  format: yaml
  label: Beepy Asks API
  slug: beepy-io-asks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-asks-api-openapi.yml
- filename: beepy-io-channels-api-openapi.yml
  format: yaml
  label: Beepy Channels API
  slug: beepy-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-channels-api-openapi.yml
- filename: beepy-io-connect-api-openapi.yml
  format: yaml
  label: Beepy Connect API
  slug: beepy-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-connect-api-openapi.yml
- filename: beepy-io-key-api-openapi.yml
  format: yaml
  label: Beepy Key API
  slug: beepy-io-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-key-api-openapi.yml
- filename: beepy-io-posts-api-openapi.yml
  format: yaml
  label: Beepy Posts API
  slug: beepy-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-posts-api-openapi.yml
- filename: beepy-io-runs-api-openapi.yml
  format: yaml
  label: Beepy Runs API
  slug: beepy-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-runs-api-openapi.yml
- filename: beepy-io-sign-in-api-openapi.yml
  format: yaml
  label: Beepy Sign In API
  slug: beepy-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-sign-in-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Beepy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Beepy secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Beepy
provider_slug: beepy-io
scheme_count: 3
schemes:
- bearerFormat: bpy_<live|dev|test>_<32 base62><6 base62 checksum>
  description: 'API key shown once in the web dashboard. Revoked, expired, unknown or malformed → the same `401 invalid_api_key`. `bpy_test_` = a test key: checked as live, nothing delivered (see `info`).'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/beepy-io-openapi.yml
  type: http
- bearerFormat: bpc_<live|test>_<32 base62><6 base62 checksum>
  description: Beepy Connect server key created on developer.beepy.io; server-side only. When the app enables request signing, Beepy-Timestamp and Beepy-Signature (v1=hex HMAC-SHA256 over <timestamp>.<METHOD>.<path and query>.<hex SHA-256 of body>) are required; a timestamp more than 300 s off returns 401 request_signature_invalid.
  name: connectKey
  scheme: bearer
  sources:
  - openapi/beepy-io-openapi.yml
  type: http
- description: The hosted MCP server and beepy login use OAuth with PKCE against https://api.beepy.io; protected resource metadata at https://mcp.beepy.io/.well-known/oauth-protected-resource/mcp advertises scope mcp:use.
  name: mcpOAuth
  sources:
  - https://docs.beepy.io/mcp
  - https://docs.beepy.io/cli/mcp
  type: oauth2
slug: beepy-io-authentication
source_filename: beepy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.beepy.io/api#authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: bpy_<live|dev|test>_<32 base62><6 base62 checksum>\n  description: 'API key shown once in the web dashboard. Revoked, expired, unknown or malformed → the same `401 invalid_api_key`. `bpy_test_` = a test key: checked as live, nothing delivered (see `info`).'\n  sources:\n  - openapi/beepy-io-openapi.yml\n- name: connectKey\n  type: http\n  scheme: bearer\n  bearerFormat: bpc_<live|test>_<32 base62><6 base62 checksum>\n  description: Beepy Connect server key created on developer.beepy.io; server-side only. When the app enables request signing, Beepy-Timestamp and Beepy-Signature (v1=hex HMAC-SHA256 over <timestamp>.<METHOD>.<path and query>.<hex SHA-256 of body>) are required; a timestamp more than 300 s off returns 401 request_signature_invalid.\n  sources:\n  - openapi/beepy-io-openapi.yml\n\
  - name: mcpOAuth\n  type: oauth2\n  description: The hosted MCP server and beepy login use OAuth with PKCE against https://api.beepy.io; protected resource metadata at https://mcp.beepy.io/.well-known/oauth-protected-resource/mcp advertises scope mcp:use.\n  sources:\n  - https://docs.beepy.io/mcp\n  - https://docs.beepy.io/cli/mcp\ndocs: https://docs.beepy.io/api#authentication\npermissions:\n- posts:write\n- asks:write\n- own:read\n- posts:read\n- asks:read\n- posts:manage\n- channels:read\n- channels:write\n- connect:links\n- connect:send\n- connect:read\nkey_controls:\n- expiry 30/90/365 days or never\n- allowed IPs (up to 20 addresses or CIDR ranges)\n- workspace key policy\n- test keys bpy_test_\nsee_also:\n- https://docs.beepy.io/security\n- https://docs.beepy.io/connect/sign-requests\n"
source_yaml_url: https://artifacts.apis.io/beepy-io/authentication/beepy-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Notification
- Push Notifications
- Approvals
- Human-in-the-loop
- MCP
- Webhook
- Developer Tools
- AI Agents
- Mobile
---
