---
anonymous_access: true
api_key_in: []
api_specs:
- filename: gasrescue-io-balances-api-openapi.yml
  format: yaml
  label: gasrescue Balances API
  slug: gasrescue-io-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-balances-api-openapi.yml
- filename: gasrescue-io-config-api-openapi.yml
  format: yaml
  label: gasrescue Config API
  slug: gasrescue-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-config-api-openapi.yml
- filename: gasrescue-io-quote-api-openapi.yml
  format: yaml
  label: gasrescue Quote API
  slug: gasrescue-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-quote-api-openapi.yml
- filename: gasrescue-io-swap-quote-api-openapi.yml
  format: yaml
  label: gasrescue Swap Quote API
  slug: gasrescue-io-swap-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-swap-quote-api-openapi.yml
- filename: gasrescue-io-transfers-api-openapi.yml
  format: yaml
  label: gasrescue Transfers API
  slug: gasrescue-io-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-transfers-api-openapi.yml
- filename: gasrescue-io-wallet-check-api-openapi.yml
  format: yaml
  label: gasrescue Wallet Check API
  slug: gasrescue-io-wallet-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-wallet-check-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: gasrescue Authentication
name_suffix: Authentication
oauth_flows: []
overview: gasrescue declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: gasrescue
provider_slug: gasrescue-io
scheme_count: 1
schemes:
- description: No API key is needed. The OpenAPI declares no securitySchemes. Each transfer is authorized by the sender wallet's own signature (EIP-712 typed data per step on EVM chains, signed transactions on Tron and Solana), returned by getSigningRequest and posted to submitSignatures.
  quote: No API key is needed. Up to 20 requests per minute per IP address.
  type: none
slug: gasrescue-io-authentication
source_filename: gasrescue-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: gasrescue authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://gasrescue.io/agents\ndocs: https://gasrescue.io/agents\nschemes:\n- type: none\n  description: No API key is needed. The OpenAPI declares no securitySchemes. Each transfer is authorized by the sender wallet's own signature (EIP-712 typed data per step on EVM chains, signed transactions on Tron and Solana), returned by getSigningRequest and posted to submitSignatures.\n  quote: No API key is needed. Up to 20 requests per minute per IP address.\n"
source_yaml_url: https://artifacts.apis.io/gasrescue-io/authentication/gasrescue-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Stablecoins
- Cryptocurrency
- Payments
- Blockchain
- Gasless Transactions
- MCP
- AI Agents
---
