---
anonymous_access: true
api_key_in: []
api_specs:
- filename: landingen24h-com-x402-api-openapi.yml
  format: yaml
  label: Landing en 24h X402 API
  slug: landingen24h-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landingen24h-com/openapi/landingen24h-com-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Landing en 24h Authentication
name_suffix: Authentication
oauth_flows: []
overview: Landing en 24h declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Landing en 24h
provider_slug: landingen24h-com
scheme_count: 3
schemes:
- description: 'No account and no API key: each call is paid in USDC with the x402 protocol (HTTP 402). v1 uses X-PAYMENT / X-PAYMENT-RESPONSE; v2 uses PAYMENT-SIGNATURE / PAYMENT-REQUIRED / PAYMENT-RESPONSE.'
  facilitator: PayAI
  name: x402 per-call payment
  networks:
  - eip155:8453 (Base)
  - eip155:137 (Polygon)
  - solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp
  type: x402
- description: https://landingen24h.com/mcp is stateless with no auth; paid tools carry the x402 PaymentPayload in params._meta["x402/payment"].
  name: MCP server
  type: none
- description: GET https://landingen24h.com/celo/ar/* priced in wARS (USDC/USDT/USAT also accepted) on Celo mainnet eip155:42220, settled by https://api.x402.celo.org
  docs: https://landingen24h.com/celo/
  name: Celo x402 (AR Data Agent)
  type: x402
slug: landingen24h-com-authentication
source_filename: landingen24h-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://landingen24h.com/api/\ndocs: https://landingen24h.com/api/\nschemes:\n- type: x402\n  name: x402 per-call payment\n  description: 'No account and no API key: each call is paid in USDC with the x402 protocol (HTTP 402). v1 uses X-PAYMENT / X-PAYMENT-RESPONSE; v2 uses PAYMENT-SIGNATURE / PAYMENT-REQUIRED / PAYMENT-RESPONSE.'\n  networks:\n  - eip155:8453 (Base)\n  - eip155:137 (Polygon)\n  - solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp\n  facilitator: PayAI\n- type: none\n  name: MCP server\n  description: https://landingen24h.com/mcp is stateless with no auth; paid tools carry the x402 PaymentPayload in params._meta[\"x402/payment\"].\n- type: x402\n  name: Celo x402 (AR Data Agent)\n  description: GET https://landingen24h.com/celo/ar/* priced in wARS (USDC/USDT/USAT also accepted) on Celo mainnet eip155:42220, settled by https://api.x402.celo.org\n  docs: https://landingen24h.com/celo/\n"
source_yaml_url: https://artifacts.apis.io/landingen24h-com/authentication/landingen24h-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Landing Pages
- Website Builder
- x402
- MCP
- Argentina
- Payments
- Cryptocurrency
- Exchange Rates
- Agent-Native
---
