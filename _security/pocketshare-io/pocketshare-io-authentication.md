---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pocketshare-io-openapi-generated.yml
  format: yaml
  label: PocketShare API
  slug: pocketshare-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocketshare-io/openapi/_ae-authored/pocketshare-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PocketShare Authentication
name_suffix: Authentication
oauth_flows: []
overview: PocketShare declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PocketShare
provider_slug: pocketshare-io
scheme_count: 3
schemes:
- description: 'Authorization: Bearer psk_... API key created with `pocketshare login` or on the API keys page (https://pocketshare.io/app/keys). Keys carry scopes; an "Agent key" is bound by the daily agent spending limit and idle timeout and can only lower limits.'
  env_var: POCKETSHARE_API_KEY
  key_prefix: psk_
  name: bearer
  scheme: bearer
  type: http
- description: '`pocketshare login` prints a link with the code filled in (https://pocketshare.io/app/device?code=...); a person approves it and the CLI stores an API key. Backed by POST /v2/auth/device and POST /v2/auth/device/token (errors authorization_pending, slow_down, access_denied, expired_token).'
  name: device-code
  operations:
  - post_v2_auth_device
  - post_v2_auth_device_token
  type: device-authorization
- description: 'MCP authorization specification (OAuth 2.1): PKCE, exact redirect addresses, tokens that work only at pocketshare.io/mcp and expire after an hour, refreshed for up to 30 days; a connected app always acts as an agent and cannot see the balance, change the account or create keys.'
  name: mcp-oauth
  surface: https://pocketshare.io/mcp
  type: oauth2
slug: pocketshare-io-authentication
source_filename: pocketshare-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://pocketshare.io/docs/reference/api/\n- https://pocketshare.io/docs/mcp/\n- https://pocketshare.io/docs/cli/\n- https://pocketshare.io/docs/agents/\ndocs: https://pocketshare.io/docs/reference/api/\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer psk_... API key created with `pocketshare login` or on the API keys page (https://pocketshare.io/app/keys). Keys carry scopes; an \"Agent key\" is bound by the daily\n    agent spending limit and idle timeout and can only lower limits.'\n  key_prefix: psk_\n  env_var: POCKETSHARE_API_KEY\n- name: device-code\n  type: device-authorization\n  description: '`pocketshare login` prints a link with the code filled in (https://pocketshare.io/app/device?code=...); a person approves it and the CLI stores an API key. Backed by POST /v2/auth/device\n    and POST /v2/auth/device/token (errors authorization_pending, slow_down, access_denied,\
  \ expired_token).'\n  operations:\n  - post_v2_auth_device\n  - post_v2_auth_device_token\n- name: mcp-oauth\n  type: oauth2\n  surface: https://pocketshare.io/mcp\n  description: 'MCP authorization specification (OAuth 2.1): PKCE, exact redirect addresses, tokens that work only at pocketshare.io/mcp and expire after an hour, refreshed for up to 30 days; a connected\n    app always acts as an agent and cannot see the balance, change the account or create keys.'\npublic_operations:\n- get_v2_phones\n- get_v2_phones_id\n- get_v2_market_phones\n- get_v2_market_phones_id\n- get_v2_model_demand\n- get_v2_billing_topup_options\n- get_v2_health\n- post_v2_auth_device\n- post_v2_auth_device_token\n"
source_yaml_url: https://artifacts.apis.io/pocketshare-io/authentication/pocketshare-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Android
- Device Cloud
- Mobile Testing
- Real Devices
- MCP
- AI Agents
- CLI
- Developer Tools
---
