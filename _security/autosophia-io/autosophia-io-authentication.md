---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autosophia-io-onchain-api-openapi.yml
  format: yaml
  label: Autosophia Onchain API
  slug: autosophia-io-onchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autosophia-io/openapi/autosophia-io-onchain-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Autosophia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Autosophia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Autosophia
provider_slug: autosophia-io
scheme_count: 1
schemes:
- description: Call without PAYMENT-SIGNATURE to receive HTTP 402 with x402 payment options ($0.01 USDC on Base eip155:8453 or Solana mainnet), then repeat the same URL with PAYMENT-SIGNATURE after payment.
  header: PAYMENT-SIGNATURE
  in: header
  legacy_header: x-payment
  name: x402
  protocol: x402 v2, scheme exact
  type: payment
slug: autosophia-io-authentication
source_filename: autosophia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.autosophia.io/openapi.json; https://api.autosophia.io/.well-known/x402; https://autosophia.io/\nschemes:\n- name: x402\n  type: payment\n  in: header\n  header: PAYMENT-SIGNATURE\n  legacy_header: x-payment\n  description: Call without PAYMENT-SIGNATURE to receive HTTP 402 with x402 payment options ($0.01 USDC on Base\n    eip155:8453 or Solana mainnet), then repeat the same URL with PAYMENT-SIGNATURE after payment.\n  protocol: x402 v2, scheme exact\nanonymous:\n- GET /\n- GET /health\n- GET /.well-known/x402\n- GET /openapi.json\nnote: No account, no API key, no OAuth. The OpenAPI declares no securitySchemes; the payment requirement is stated\n  in info.x-guidance and expressed as a 402 response.\n"
source_yaml_url: https://artifacts.apis.io/autosophia-io/authentication/autosophia-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- x402
- Blockchain
- Solana
- Base
- Cryptocurrency
- AI Agents
- Token Risk
- Video Generation
- Payments
---
