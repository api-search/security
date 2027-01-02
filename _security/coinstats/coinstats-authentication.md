---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: coinstats-openapi.yml
  format: yaml
  label: CoinStats Public API
  slug: coinstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinstats/openapi/coinstats-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: CoinStats Authentication
name_suffix: Authentication
oauth_flows: []
overview: CoinStats secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CoinStats
provider_slug: coinstats
scheme_count: 2
schemes:
- description: API key required to access the endpoints. Generate one from your dashboard at https://openapi.coinstats.app and pass it in the `X-API-KEY` request header. Never expose your key in client-side code.
  in: header
  name: X-API-KEY
  parameter: X-API-KEY
  sources:
  - openapi/coinstats-openapi.yml
  type: apiKey
- bearerFormat: OAuth2.1
  description: 'OAuth 2.1 access token issued by the CoinStats authorization server. Pass as `Authorization: Bearer <token>`. Used by hosted MCP clients (Claude, Cursor, Codex) and any OAuth-capable consumer. For dashboard-issued keys, prefer the `X-API-KEY` header instead.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/coinstats-openapi.yml
  type: http
slug: coinstats-authentication
source_filename: coinstats-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/coinstats-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: X-API-KEY\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: API key required to access the endpoints. Generate one from your dashboard at\n    https://openapi.coinstats.app and pass it in the `X-API-KEY` request header. Never expose\n    your key in client-side code.\n  sources:\n  - openapi/coinstats-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: OAuth2.1\n  description: 'OAuth 2.1 access token issued by the CoinStats authorization server. Pass as\n    `Authorization: Bearer <token>`. Used by hosted MCP clients (Claude, Cursor, Codex) and\n    any OAuth-capable consumer. For dashboard-issued keys, prefer the `X-API-KEY` header instead.'\n  sources:\n  - openapi/coinstats-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/coinstats/authentication/coinstats-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Cryptocurrency
- Public APIs
- Crypto Tracker
- DeFi
- NFT
- Exchange Integration
- Market Data
- Wallets
- MCP
---
