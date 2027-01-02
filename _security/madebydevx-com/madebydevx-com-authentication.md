---
anonymous_access: true
api_key_in: []
api_specs:
- filename: madebydevx-com-credit-api-openapi.yml
  format: yaml
  label: DevX Credit API
  slug: madebydevx-com-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-credit-api-openapi.yml
- filename: madebydevx-com-ensure-api-openapi.yml
  format: yaml
  label: DevX Ensure API
  slug: madebydevx-com-ensure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-ensure-api-openapi.yml
- filename: madebydevx-com-gas-api-openapi.yml
  format: yaml
  label: DevX Gas API
  slug: madebydevx-com-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-gas-api-openapi.yml
- filename: madebydevx-com-health-api-openapi.yml
  format: yaml
  label: DevX Health API
  slug: madebydevx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-health-api-openapi.yml
- filename: madebydevx-com-order-api-openapi.yml
  format: yaml
  label: DevX Order API
  slug: madebydevx-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-order-api-openapi.yml
- filename: madebydevx-com-quote-api-openapi.yml
  format: yaml
  label: DevX Quote API
  slug: madebydevx-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-quote-api-openapi.yml
- filename: madebydevx-com-status-api-openapi.yml
  format: yaml
  label: DevX Status API
  slug: madebydevx-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-status-api-openapi.yml
- filename: madebydevx-com-wallet-api-openapi.yml
  format: yaml
  label: DevX Wallet API
  slug: madebydevx-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-wallet-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DevX Authentication
name_suffix: Authentication
oauth_flows: []
overview: DevX declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: DevX
provider_slug: madebydevx-com
scheme_count: 3
schemes:
- applies_to:
  - buyGas
  - buyGasPost
  - buyCredit
  - buyCreditPost
  asset: USDC
  flow: Unauthenticated request returns HTTP 402; client signs an EIP-3009 authorization and retries the identical request.
  name: x402
  network: eip155:8453
  protocol: x402 (v2 PAYMENT-REQUIRED header; v1 accepts[])
  type: payment
- applies_to:
  - buyGasPost
  description: Prepaid credit is spent with an EIP-191 personal_sign message from GET /v1/credit/message, posted to POST /v1/gas.
  name: credit-signature
  type: signed-message
- applies_to:
  - quote
  - ensureGas
  - wallet
  - creditMessage
  - order
  - status
  - health
  name: anonymous
  type: none
slug: madebydevx-com-authentication
source_filename: madebydevx-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AgentGas authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://agentgas.madebydevx.com/openapi.json\ndocs: https://agentgas.madebydevx.com/llms.txt\nsummary: 'No credentials: the OpenAPI declares no securitySchemes and states \"No account, no API key, no KYC.\" Paid operations are gated by an x402 payment, not an identity.'\nschemes:\n- name: x402\n  type: payment\n  protocol: x402 (v2 PAYMENT-REQUIRED header; v1 accepts[])\n  network: eip155:8453\n  asset: USDC\n  applies_to:\n  - buyGas\n  - buyGasPost\n  - buyCredit\n  - buyCreditPost\n  flow: Unauthenticated request returns HTTP 402; client signs an EIP-3009 authorization and retries the identical request.\n- name: credit-signature\n  type: signed-message\n  description: Prepaid credit is spent with an EIP-191 personal_sign message from GET /v1/credit/message, posted to POST /v1/gas.\n  applies_to:\n  - buyGasPost\n- name: anonymous\n  type: none\n  applies_to:\n  - quote\n  - ensureGas\n  - wallet\n\
  \  - creditMessage\n  - order\n  - status\n  - health\n"
source_yaml_url: https://artifacts.apis.io/madebydevx-com/authentication/madebydevx-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Payments
- x402
- Cryptocurrency
- Blockchain
- Gas
- MCP
- A2A
---
