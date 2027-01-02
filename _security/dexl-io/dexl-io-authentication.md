---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dexl-io-agents-api-openapi.yml
  format: yaml
  label: DexL Agents API
  slug: dexl-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-agents-api-openapi.yml
- filename: dexl-io-build-tx-api-openapi.yml
  format: yaml
  label: DexL Build Tx API
  slug: dexl-io-build-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-build-tx-api-openapi.yml
- filename: dexl-io-tokens-api-openapi.yml
  format: yaml
  label: DexL Tokens API
  slug: dexl-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-tokens-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DexL Authentication
name_suffix: Authentication
oauth_flows: []
overview: DexL declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DexL
provider_slug: dexl-io
scheme_count: 1
schemes:
- description: No API keys and no sign-up. A request without payment returns 402 Payment Required with the exact price and payment address in the response headers; the agent signs a gasless EIP-3009 authorization (USDC on Base or Arbitrum via Coinbase's CDP facilitator, USDG on Robinhood Chain via DexL's own relayer-based facilitator) and retries with the payment attached.
  name: x402 per-request payment
  networks:
  - eip155:8453 (Base)
  - eip155:42161 (Arbitrum)
  - eip155:4663 (Robinhood Chain)
  type: x402
slug: dexl-io-authentication
source_filename: dexl-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dexl.io/api\ndocs: https://dexl.io/api\nname: DexL authentication\nschemes:\n- type: x402\n  name: x402 per-request payment\n  description: No API keys and no sign-up. A request without payment returns 402 Payment Required with the exact price and payment address in the response headers; the agent signs a gasless EIP-3009 authorization (USDC on Base or Arbitrum via Coinbase's CDP facilitator, USDG on Robinhood Chain via DexL's own relayer-based facilitator) and retries with the payment attached.\n  networks: ['eip155:8453 (Base)', 'eip155:42161 (Arbitrum)', 'eip155:4663 (Robinhood Chain)']\nnote: openapi/dexl-io-openapi.yml declares no securitySchemes. The separate DexL Agents gateway (agents.dexl.io, per the dexl-agents npm README) also accepts an optional API key (\"dexl_...\") that identifies the caller and raises the rate limit without replacing payment, and an operator admin key (DEXL_ADMIN_KEY) for job/org endpoints.\n"
source_yaml_url: https://artifacts.apis.io/dexl-io/authentication/dexl-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Blockchain
- Social FI
- Token Launchpad
- DeFi
- x402
- AI Agents
- MCP
---
