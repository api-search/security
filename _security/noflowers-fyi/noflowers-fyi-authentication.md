---
anonymous_access: true
api_key_in: []
api_specs:
- filename: noflowers-fyi-carry-json-api-openapi.yml
  format: yaml
  label: No Flowers Carry.json API
  slug: noflowers-fyi-carry-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-carry-json-api-openapi.yml
- filename: noflowers-fyi-funnel-api-openapi.yml
  format: yaml
  label: No Flowers Funnel API
  slug: noflowers-fyi-funnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-funnel-api-openapi.yml
- filename: noflowers-fyi-health-api-openapi.yml
  format: yaml
  label: No Flowers Health API
  slug: noflowers-fyi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-health-api-openapi.yml
- filename: noflowers-fyi-holosol-json-api-openapi.yml
  format: yaml
  label: No Flowers Holosol.json API
  slug: noflowers-fyi-holosol-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-holosol-json-api-openapi.yml
- filename: noflowers-fyi-live-json-api-openapi.yml
  format: yaml
  label: No Flowers Live.json API
  slug: noflowers-fyi-live-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-live-json-api-openapi.yml
- filename: noflowers-fyi-mcp-api-openapi.yml
  format: yaml
  label: No Flowers MCP API
  slug: noflowers-fyi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-mcp-api-openapi.yml
- filename: noflowers-fyi-myield-json-api-openapi.yml
  format: yaml
  label: No Flowers Myield.json API
  slug: noflowers-fyi-myield-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-myield-json-api-openapi.yml
- filename: noflowers-fyi-x402-api-openapi.yml
  format: yaml
  label: No Flowers X402 API
  slug: noflowers-fyi-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: No Flowers Authentication
name_suffix: Authentication
oauth_flows: []
overview: No Flowers declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: No Flowers
provider_slug: noflowers-fyi
scheme_count: 3
schemes:
- description: GET /api/x402/games, telemetry JSON, /health, MCP and A2A discovery are anonymous; no accounts exist (privacy page).
  scope: discovery
  type: none
- description: HTTP 402 with base64 PAYMENT-REQUIRED; settle x402 v2 in USDC on Solana or Base/Elysium via PayAI, Kobaru or Ultravioleta facilitators, after 3 free trial calls/IP/24h.
  scope: paid game endpoints
  type: x402
- description: Session token obtained from the zero-SDK claim flow at https://holosol.xyz/x402/claim.
  in: header
  name: X-Holosol-Session
  scope: paid game endpoints
  type: apiKey
slug: noflowers-fyi-authentication
source_filename: noflowers-fyi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: No Flowers authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://noflowers.fyi/llms.txt; https://noflowers.fyi/openapi.json (x-payment-info)\ndocs: https://noflowers.fyi/llms.txt\nschemes:\n- type: none\n  scope: discovery\n  description: GET /api/x402/games, telemetry JSON, /health, MCP and A2A discovery\n    are anonymous; no accounts exist (privacy page).\n- type: x402\n  scope: paid game endpoints\n  description: HTTP 402 with base64 PAYMENT-REQUIRED; settle x402 v2 in USDC on Solana\n    or Base/Elysium via PayAI, Kobaru or Ultravioleta facilitators, after 3 free trial\n    calls/IP/24h.\n- type: apiKey\n  in: header\n  name: X-Holosol-Session\n  scope: paid game endpoints\n  description: Session token obtained from the zero-SDK claim flow at https://holosol.xyz/x402/claim.\n"
source_yaml_url: https://artifacts.apis.io/noflowers-fyi/authentication/noflowers-fyi-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- DeFi
- x402
- MCP
- Payments
- Blockchain
- AI Agents
---
