---
anonymous_access: true
api_key_in:
- header
api_specs:
- filename: ftkai-io-bundle-api-openapi.yml
  format: yaml
  label: FTK Bundle API
  slug: ftkai-io-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-bundle-api-openapi.yml
- filename: ftkai-io-funding-api-openapi.yml
  format: yaml
  label: FTK Funding API
  slug: ftkai-io-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-funding-api-openapi.yml
- filename: ftkai-io-payguard-api-openapi.yml
  format: yaml
  label: FTK Payguard API
  slug: ftkai-io-payguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-payguard-api-openapi.yml
- filename: ftkai-io-polymarket-api-openapi.yml
  format: yaml
  label: FTK Polymarket API
  slug: ftkai-io-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-polymarket-api-openapi.yml
- filename: ftkai-io-spreads-api-openapi.yml
  format: yaml
  label: FTK Spreads API
  slug: ftkai-io-spreads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-spreads-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FTK Authentication
name_suffix: Authentication
oauth_flows: []
overview: FTK secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FTK
provider_slug: ftkai-io
scheme_count: 3
schemes:
- description: x402 payment proof sent after the initial 402 challenge.
  flow: GET without payment -> 402 with PAYMENT-REQUIRED (base64 JSON accepts[]) -> sign EIP-3009 transferWithAuthorization (exact scheme, USDC on Base eip155:8453) -> retry with PAYMENT-SIGNATURE -> 200 with PAYMENT-RESPONSE
  in: header
  name: X402Payment
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/ftkai-io-openapi.yml
  - https://api.ftkai.io/llms.txt
  type: apiKey
- description: Optional key for the monthly plan, issued by hand after a USDC transfer and an EIP-191 wallet signature are emailed to the provider; valid 30 days; calls with a valid key skip the x402 payment. Not declared in the OpenAPI.
  in: header
  name: MonthlyPlanKey
  parameter: x-api-key
  sources:
  - https://api.ftkai.io/llms.txt
  type: apiKey
- description: The hosted MCP endpoint https://api.ftkai.io/mcp is zero-key.
  name: None (MCP)
  sources:
  - https://ftkai.io/skill.md
  type: none
slug: ftkai-io-authentication
source_filename: ftkai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.ftkai.io/llms.txt\ndocs: https://api.ftkai.io/llms.txt\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  note: Pay per call needs no account, no API key and no login; each call is authorised by an x402 payment. An optional monthly-plan key is sent as x-api-key. The hosted MCP server and free/sample endpoints need no credentials.\nschemes:\n- name: X402Payment\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: x402 payment proof sent after the initial 402 challenge.\n  flow: GET without payment -> 402 with PAYMENT-REQUIRED (base64 JSON accepts[]) -> sign EIP-3009 transferWithAuthorization (exact scheme, USDC on Base eip155:8453) -> retry with PAYMENT-SIGNATURE -> 200 with PAYMENT-RESPONSE\n  sources:\n  - openapi/ftkai-io-openapi.yml\n  - https://api.ftkai.io/llms.txt\n- name: MonthlyPlanKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Optional key for\
  \ the monthly plan, issued by hand after a USDC transfer and an EIP-191 wallet signature are emailed to the provider; valid 30 days; calls with a valid key skip the x402 payment. Not declared in the OpenAPI.\n  sources:\n  - https://api.ftkai.io/llms.txt\n- name: None (MCP)\n  type: none\n  description: The hosted MCP endpoint https://api.ftkai.io/mcp is zero-key.\n  sources:\n  - https://ftkai.io/skill.md\n"
source_yaml_url: https://artifacts.apis.io/ftkai-io/authentication/ftkai-io-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- Cryptocurrency
- Market Data
- Prediction Markets
- x402
- MCP
- AI Agents
- DeFi
- Quantitative Trading
- AI Trading
- Derivatives
- Non-Custodial Vaults
- Ethereum
- Institutional LPs
---
