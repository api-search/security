---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: payperbyte-io-discovery-api-openapi.yml
  format: yaml
  label: PayPerByte Discovery API
  slug: payperbyte-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperbyte-io/openapi/payperbyte-io-discovery-api-openapi.yml
- filename: payperbyte-io-feeds-api-openapi.yml
  format: yaml
  label: PayPerByte Feeds API
  slug: payperbyte-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperbyte-io/openapi/payperbyte-io-feeds-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PayPerByte Authentication
name_suffix: Authentication
oauth_flows: []
overview: PayPerByte secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PayPerByte
provider_slug: payperbyte-io
scheme_count: 1
schemes:
- description: x402 pay-per-call — NOT a static API key. An unpaid request returns HTTP 402 with the payment challenge in the `payment-required` response header (x402 v2). An x402 client pays the quoted USDC on Base (network eip155:8453) — a wallet signs an EIP-3009 `transferWithAuthorization` and the facilitator settles on-chain — then encodes the signed payment payload and retries with it in the `X-PAYMENT` re
  in: header
  name: x402Payment
  parameter: X-PAYMENT
  sources:
  - openapi/payperbyte-io-x402-gateway-openapi.yml
  type: apiKey
slug: payperbyte-io-authentication
source_filename: payperbyte-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/payperbyte-io-x402-gateway-openapi.yml; https://www.payperbyte.io/docs/quickstart\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402Payment\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: x402 pay-per-call — NOT a static API key. An unpaid request returns HTTP 402 with the payment challenge in the `payment-required` response header (x402 v2). An x402 client pays the quoted USDC on Base (network eip155:8453) — a wallet signs an EIP-3009 `transferWithAuthorization` and the facilitator settles on-chain — then encodes the signed payment payload and retries with it in the `X-PAYMENT` re\n  sources:\n  - openapi/payperbyte-io-x402-gateway-openapi.yml\ndocs: https://www.payperbyte.io/docs/quickstart\nnotes:\n- 'The x402Payment scheme is modelled as apiKey in the contract but is a per-request signed payment payload, not a credential: \"No API key, no signup, no token.\"\
  \ (quickstart).'\n- 'Settlement: USDC on Base mainnet (eip155:8453) via EIP-3009 transferWithAuthorization, submitted by an x402 facilitator; result in the X-PAYMENT-RESPONSE header.'\n- Free operations (GET /feeds, GET /health) need no payment. The MCP server needs a wallet PRIVATE_KEY in its env only for paying and on-chain tools; discovery tools are read-only without it.\n"
source_yaml_url: https://artifacts.apis.io/payperbyte-io/authentication/payperbyte-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AI Agents
- Data Feed
- Oracle
- x402
- Micropayments
- Cryptocurrency
- USDC
- MCP
- Attestation
---
