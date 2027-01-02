---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: molpha-io-catalog-and-sources-api-openapi.yml
  format: yaml
  label: Molpha Catalog and sources API
  slug: molpha-io-catalog-and-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-catalog-and-sources-api-openapi.yml
- filename: molpha-io-chain-api-openapi.yml
  format: yaml
  label: Molpha Chain API
  slug: molpha-io-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-chain-api-openapi.yml
- filename: molpha-io-derived-api-openapi.yml
  format: yaml
  label: Molpha Derived API
  slug: molpha-io-derived-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-derived-api-openapi.yml
- filename: molpha-io-dex-api-openapi.yml
  format: yaml
  label: Molpha DEX API
  slug: molpha-io-dex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-dex-api-openapi.yml
- filename: molpha-io-gateway-api-openapi.yml
  format: yaml
  label: Molpha Gateway API
  slug: molpha-io-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-gateway-api-openapi.yml
- filename: molpha-io-health-api-openapi.yml
  format: yaml
  label: Molpha Health API
  slug: molpha-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-health-api-openapi.yml
- filename: molpha-io-lending-api-openapi.yml
  format: yaml
  label: Molpha Lending API
  slug: molpha-io-lending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-lending-api-openapi.yml
- filename: molpha-io-nodes-api-openapi.yml
  format: yaml
  label: Molpha Nodes API
  slug: molpha-io-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-nodes-api-openapi.yml
- filename: molpha-io-oracle-api-openapi.yml
  format: yaml
  label: Molpha Oracle API
  slug: molpha-io-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-oracle-api-openapi.yml
- filename: molpha-io-perps-api-openapi.yml
  format: yaml
  label: Molpha Perps API
  slug: molpha-io-perps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-perps-api-openapi.yml
- filename: molpha-io-position-api-openapi.yml
  format: yaml
  label: Molpha Position API
  slug: molpha-io-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-position-api-openapi.yml
- filename: molpha-io-providers-api-openapi.yml
  format: yaml
  label: Molpha Providers API
  slug: molpha-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-providers-api-openapi.yml
- filename: molpha-io-raw-state-api-openapi.yml
  format: yaml
  label: Molpha Raw state API
  slug: molpha-io-raw-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-raw-state-api-openapi.yml
- filename: molpha-io-reference-data-api-openapi.yml
  format: yaml
  label: Molpha Reference data API
  slug: molpha-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-reference-data-api-openapi.yml
- filename: molpha-io-round-api-openapi.yml
  format: yaml
  label: Molpha Round API
  slug: molpha-io-round-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-round-api-openapi.yml
- filename: molpha-io-session-api-openapi.yml
  format: yaml
  label: Molpha Session API
  slug: molpha-io-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-session-api-openapi.yml
- filename: molpha-io-source-api-openapi.yml
  format: yaml
  label: Molpha Source API
  slug: molpha-io-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-source-api-openapi.yml
- filename: molpha-io-token-api-openapi.yml
  format: yaml
  label: Molpha Token API
  slug: molpha-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-token-api-openapi.yml
- filename: molpha-io-wallet-api-openapi.yml
  format: yaml
  label: Molpha Wallet API
  slug: molpha-io-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-wallet-api-openapi.yml
- filename: molpha-io-x402-api-openapi.yml
  format: yaml
  label: Molpha X402 API
  slug: molpha-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-x402-api-openapi.yml
- filename: molpha-io-yield-api-openapi.yml
  format: yaml
  label: Molpha Yield API
  slug: molpha-io-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/molpha-io/openapi/molpha-io-yield-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Molpha Authentication
name_suffix: Authentication
oauth_flows: []
overview: Molpha secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Molpha
provider_slug: molpha-io
scheme_count: 2
schemes:
- description: Session token from `POST /v1/session` (sign in with the subscription owner's or a delegate's wallet). Each value uses one round of the plan's quota.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/molpha-io-data-openapi.yml
  - openapi/molpha-io-gateway-openapi.yml
  type: http
- description: Base64 x402 v2 payment payload for the quote a request without it receives (`402`, `PAYMENT-REQUIRED`).
  in: header
  name: X402Payment
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/molpha-io-data-openapi.yml
  type: apiKey
slug: molpha-io-authentication
source_filename: molpha-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/molpha-io-data-openapi.yml, openapi/molpha-io-gateway-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Session token from `POST /v1/session` (sign in with the subscription owner's\n    or a delegate's wallet). Each value uses one round of the plan's quota.\n  sources:\n  - openapi/molpha-io-data-openapi.yml\n  - openapi/molpha-io-gateway-openapi.yml\n- name: X402Payment\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: Base64 x402 v2 payment payload for the quote a request without it receives (`402`,\n    `PAYMENT-REQUIRED`).\n  sources:\n  - openapi/molpha-io-data-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/molpha-io/authentication/molpha-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Oracle
- Blockchain
- Web3
- Solana
- Data Attestation
- MCP
- x402
- AI Agents
- DeFi
---
