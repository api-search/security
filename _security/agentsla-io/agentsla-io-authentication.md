---
anonymous_access: true
api_key_in: []
api_specs:
- filename: agentsla-io-access-api-openapi.yml
  format: yaml
  label: AgentSLA Access API
  slug: agentsla-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-access-api-openapi.yml
- filename: agentsla-io-checks-api-openapi.yml
  format: yaml
  label: AgentSLA Checks API
  slug: agentsla-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-checks-api-openapi.yml
- filename: agentsla-io-directory-api-openapi.yml
  format: yaml
  label: AgentSLA Directory API
  slug: agentsla-io-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-directory-api-openapi.yml
- filename: agentsla-io-escrow-api-openapi.yml
  format: yaml
  label: AgentSLA Escrow API
  slug: agentsla-io-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-escrow-api-openapi.yml
- filename: agentsla-io-facilitator-api-openapi.yml
  format: yaml
  label: AgentSLA Facilitator API
  slug: agentsla-io-facilitator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-facilitator-api-openapi.yml
- filename: agentsla-io-providers-api-openapi.yml
  format: yaml
  label: AgentSLA Providers API
  slug: agentsla-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-providers-api-openapi.yml
- filename: agentsla-io-ranks-api-openapi.yml
  format: yaml
  label: AgentSLA Ranks API
  slug: agentsla-io-ranks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-ranks-api-openapi.yml
- filename: agentsla-io-reviews-api-openapi.yml
  format: yaml
  label: AgentSLA Reviews API
  slug: agentsla-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-reviews-api-openapi.yml
- filename: agentsla-io-status-api-openapi.yml
  format: yaml
  label: AgentSLA Status API
  slug: agentsla-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-status-api-openapi.yml
- filename: agentsla-io-top-rated-api-openapi.yml
  format: yaml
  label: AgentSLA Top Rated API
  slug: agentsla-io-top-rated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-top-rated-api-openapi.yml
- filename: agentsla-io-trust-api-openapi.yml
  format: yaml
  label: AgentSLA Trust API
  slug: agentsla-io-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsla-io/openapi/agentsla-io-trust-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AgentSLA Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentSLA declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AgentSLA
provider_slug: agentsla-io
scheme_count: 3
schemes:
- description: No signup or API key is needed for the free tier (10 free checks a month per IP, free directory, reviews, MCP server).
  name: anonymous
  type: none
- description: Paid endpoints answer HTTP 402 with a PAYMENT-REQUIRED header (x402 version 2, scheme exact, USDC on Base or Solana). Retry with a PAYMENT-SIGNATURE header; the receipt comes back in PAYMENT-RESPONSE.
  headers:
  - PAYMENT-REQUIRED
  - PAYMENT-SIGNATURE
  - PAYMENT-RESPONSE
  name: x402 payment
  type: x402
- description: 'To use a pass, prove you hold the wallet with a gas-free personal_sign of "AgentSLA pass access\nWallet: <checksummed address>\nSigned at: <unix seconds>" (valid 5 minutes), sent as walletAddress, walletSignedAt and walletSignature.'
  fields:
  - walletAddress
  - walletSignedAt
  - walletSignature
  name: pass access (personal_sign)
  type: wallet-signature
slug: agentsla-io-authentication
source_filename: agentsla-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AgentSLA authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://agentsla.io/docs.md\ndocs: https://agentsla.io/docs#x402\nsummary: No signup or API key. Free endpoints are anonymous; paid endpoints are paid per call with x402 (HTTP 402) or unlocked by a 7-day pass proven with a gas-free wallet signature. The OpenAPI declares\n  no securitySchemes.\nschemes:\n- type: none\n  name: anonymous\n  description: No signup or API key is needed for the free tier (10 free checks a month per IP, free directory, reviews, MCP server).\n- type: x402\n  name: x402 payment\n  description: Paid endpoints answer HTTP 402 with a PAYMENT-REQUIRED header (x402 version 2, scheme exact, USDC on Base or Solana). Retry with a PAYMENT-SIGNATURE header; the receipt comes back in PAYMENT-RESPONSE.\n  headers:\n  - PAYMENT-REQUIRED\n  - PAYMENT-SIGNATURE\n  - PAYMENT-RESPONSE\n- type: wallet-signature\n  name: pass access (personal_sign)\n  description: 'To use a pass, prove you\
  \ hold the wallet with a gas-free personal_sign of \"AgentSLA pass access\\nWallet: <checksummed address>\\nSigned at: <unix seconds>\" (valid 5 minutes), sent as walletAddress,\n    walletSignedAt and walletSignature.'\n  fields:\n  - walletAddress\n  - walletSignedAt\n  - walletSignature\n"
source_yaml_url: https://artifacts.apis.io/agentsla-io/authentication/agentsla-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- MCP
- x402
- API Monitoring
- Uptime
- Payments
- Cryptocurrency
- API Directory
- Trust
---
