---
anonymous_access: false
api_key_in: []
api_specs:
- filename: api-json
  format: yaml
  label: FBYT Bot API
  slug: fbyt-bot-api
  spec_type: OpenAPI
  url: https://api.fbyt.io/swagger/api-json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: FBYT Authentication
name_suffix: Authentication
oauth_flows: []
overview: FBYT declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: FBYT
provider_slug: fbyt-io
scheme_count: 3
schemes:
- applies_to: REST API https://api.fbyt.io and MCP https://mcp.fbyt.io/mcp
  format: fbyt_…
  header: X-API-Key
  in: header
  name: X-API-Key
  type: apiKey
- applies_to: hosted MCP server https://mcp.fbyt.io/mcp
  name: Bearer
  note: 'Authorization: Bearer <FBYT bot API key>'
  scheme: bearer
  type: http
- name: Ed25519 request signature
  note: Optionally, a key can require an Ed25519 signature on every request, over the method, path, body, time and a one-time nonce, and accept calls only from the IPs you list. Signing key prefix fbytsk_; signed keys work with the local stdio MCP server only.
  optional: true
  type: signature
slug: fbyt-io-authentication
source_filename: fbyt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://fbyt.io/developers\ndocs: https://app.fbyt.io/developers/authentication\nsummary: API keys created in the FBYT app (Bot Trading -> API keys) with scopes read, trade, lend and perps, optionally limited to some vaults,\n  optionally requiring an Ed25519 request signature and an IP allowlist.\nschemes:\n- name: X-API-Key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  format: fbyt_…\n  applies_to: REST API https://api.fbyt.io and MCP https://mcp.fbyt.io/mcp\n- name: Bearer\n  type: http\n  scheme: bearer\n  applies_to: hosted MCP server https://mcp.fbyt.io/mcp\n  note: 'Authorization: Bearer <FBYT bot API key>'\n- name: Ed25519 request signature\n  type: signature\n  optional: true\n  note: Optionally, a key can require an Ed25519 signature on every request, over the method, path, body, time and a one-time nonce, and accept\n    calls only from the IPs you list. Signing key prefix fbytsk_; signed keys work with the\
  \ local stdio MCP server only.\nscopes:\n- scope: read\n- scope: trade\n- scope: lend\n- scope: perps\nnot_via_api:\n- Register as a manager, create or close a vault\n- Accept the Automated Trading terms\n- Create, list and revoke API keys\n- Authorize the trading delegate\n- Enable or disable perps\n- Claim management and performance fees\n- Investor deposits and withdrawals\n"
source_yaml_url: https://artifacts.apis.io/fbyt-io/authentication/fbyt-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- DeFi
- Solana
- Asset Management
- Trading
- Vault
- MCP
- Webhook
- Perpetual Futures
---
