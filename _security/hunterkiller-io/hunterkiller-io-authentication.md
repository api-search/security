---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: hunterkiller-io-public-api-openapi.yml
  format: yaml
  label: Hunter Killer Public API
  slug: public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-public-api-openapi.yml
- filename: hunterkiller-io-levels-api-openapi.yml
  format: yaml
  label: Hunter Killer Liquidation Levels API
  slug: levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-levels-api-openapi.yml
- filename: hunterkiller-io-agents-api-openapi.yml
  format: yaml
  label: Hunter Killer Agents API
  slug: hunterkiller-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-agents-api-openapi.yml
- filename: hunterkiller-io-desk-read-api-openapi.yml
  format: yaml
  label: Hunter Killer Desk Read API
  slug: hunterkiller-io-desk-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-desk-read-api-openapi.yml
- filename: hunterkiller-io-feeds-api-openapi.yml
  format: yaml
  label: Hunter Killer Feeds API
  slug: hunterkiller-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-feeds-api-openapi.yml
- filename: hunterkiller-io-healthz-api-openapi.yml
  format: yaml
  label: Hunter Killer Healthz API
  slug: hunterkiller-io-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-healthz-api-openapi.yml
- filename: hunterkiller-io-proof-api-openapi.yml
  format: yaml
  label: Hunter Killer Proof API
  slug: hunterkiller-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-proof-api-openapi.yml
- filename: hunterkiller-io-receipts-json-api-openapi.yml
  format: yaml
  label: Hunter Killer Receipts.json API
  slug: hunterkiller-io-receipts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-receipts-json-api-openapi.yml
- filename: hunterkiller-io-well-known-api-openapi.yml
  format: yaml
  label: Hunter Killer .well Known API
  slug: hunterkiller-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunterkiller-io/openapi/hunterkiller-io-well-known-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Hunter Killer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hunter Killer secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Hunter Killer
provider_slug: hunterkiller-io
scheme_count: 3
schemes:
- description: 'Authorization: Bearer hk_live_...'
  name: bearer
  scheme: bearer
  sources:
  - openapi/hunterkiller-io-levels-api-openapi.yml
  - openapi/hunterkiller-io-public-api-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/hunterkiller-io-levels-api-openapi.yml
  - openapi/hunterkiller-io-public-api-openapi.yml
  type: apiKey
- in: cookie
  name: sessionCookie
  parameter: hk_auth
  sources:
  - openapi/hunterkiller-io-public-api-openapi.yml
  type: apiKey
slug: hunterkiller-io-authentication
source_filename: hunterkiller-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://hunterkiller.io/docs\n- openapi/hunterkiller-io-levels-api-openapi.yml\n- openapi/hunterkiller-io-public-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer hk_live_...'\n  sources:\n  - openapi/hunterkiller-io-levels-api-openapi.yml\n  - openapi/hunterkiller-io-public-api-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/hunterkiller-io-levels-api-openapi.yml\n  - openapi/hunterkiller-io-public-api-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: hk_auth\n  sources:\n  - openapi/hunterkiller-io-public-api-openapi.yml\ndocs: https://hunterkiller.io/docs\nnotes:\n- 'Every /api/v1/* call requires a Bearer API key: Authorization header (preferred) or x-api-key header.'\n- Keyless calls read\
  \ the 2 hour delayed tier on the free coins.\n- Keys issued self-serve via POST /api/keys/mine (secret shown once); free delayed key via POST /api/keys/free;\n  key management authenticates with the logged-in session cookie, not an API key.\n- 'Machine payments: x402 per-call (USDC on Base) or a key minted from a paid on-chain balance.'\n- 'MCP: same Bearer key header; no header gives public tools and protocol discovery.'\n"
source_yaml_url: https://artifacts.apis.io/hunterkiller-io/authentication/hunterkiller-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Crypto
- Cryptocurrency
- Derivatives
- Liquidations
- Market Data
- Trading
- Analytics
- MCP
---
