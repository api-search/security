---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: payzum-com-buyer-api-openapi.yml
  format: yaml
  label: Payzum Buyer API
  slug: payzum-com-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-buyer-api-openapi.yml
- filename: payzum-com-export-api-openapi.yml
  format: yaml
  label: Payzum Export API
  slug: payzum-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-export-api-openapi.yml
- filename: payzum-com-mass-payout-evm-api-openapi.yml
  format: yaml
  label: Payzum Mass Payout Evm API
  slug: payzum-com-mass-payout-evm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-mass-payout-evm-api-openapi.yml
- filename: payzum-com-mass-payout-utxo-api-openapi.yml
  format: yaml
  label: Payzum Mass Payout Utxo API
  slug: payzum-com-mass-payout-utxo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-mass-payout-utxo-api-openapi.yml
- filename: payzum-com-nc-payout-api-openapi.yml
  format: yaml
  label: Payzum Nc Payout API
  slug: payzum-com-nc-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-nc-payout-api-openapi.yml
- filename: payzum-com-operator-api-openapi.yml
  format: yaml
  label: Payzum Operator API
  slug: payzum-com-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-operator-api-openapi.yml
- filename: payzum-com-payments-api-openapi.yml
  format: yaml
  label: Payzum Payments API
  slug: payzum-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-payments-api-openapi.yml
- filename: payzum-com-public-api-openapi.yml
  format: yaml
  label: Payzum Public API
  slug: payzum-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-public-api-openapi.yml
- filename: payzum-com-x402-api-openapi.yml
  format: yaml
  label: Payzum X402 API
  slug: payzum-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-x402-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Payzum Authentication
name_suffix: Authentication
oauth_flows: []
overview: Payzum secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Payzum
provider_slug: payzum-com
scheme_count: 2
schemes:
- description: 64-char hex merchant key (values shorter than 32 chars are rejected as malformed).
  in: header
  name: merchantApiKey
  parameter: x-api-key
  sources:
  - openapi/payzum-com-openapi.yml
  type: apiKey
- description: Internal operator secret. Not issued to merchants.
  in: header
  name: operatorKey
  parameter: X-Operator-Key
  sources:
  - openapi/payzum-com-openapi.yml
  type: apiKey
slug: payzum-com-authentication
source_filename: payzum-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/payzum-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: merchantApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 64-char hex merchant key (values shorter than 32 chars are rejected as malformed).\n  sources:\n  - openapi/payzum-com-openapi.yml\n- name: operatorKey\n  type: apiKey\n  in: header\n  parameter: X-Operator-Key\n  description: Internal operator secret. Not issued to merchants.\n  sources:\n  - openapi/payzum-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/payzum-com/authentication/payzum-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Payments
- Cryptocurrency
- Payment Gateway
- Stablecoins
- Checkout
- Webhook
- Payouts
- x402
---
