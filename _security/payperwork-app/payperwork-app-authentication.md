---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: payperwork-app-decisions-api-openapi.yml
  format: yaml
  label: PayperAnswer Decisions API
  slug: payperwork-app-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-decisions-api-openapi.yml
- filename: payperwork-app-drops-api-openapi.yml
  format: yaml
  label: PayperAnswer Drops API
  slug: payperwork-app-drops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-drops-api-openapi.yml
- filename: payperwork-app-images-api-openapi.yml
  format: yaml
  label: PayperAnswer Images API
  slug: payperwork-app-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-images-api-openapi.yml
- filename: payperwork-app-inference-api-openapi.yml
  format: yaml
  label: PayperAnswer Inference API
  slug: payperwork-app-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-inference-api-openapi.yml
- filename: payperwork-app-meta-api-openapi.yml
  format: yaml
  label: PayperAnswer Meta API
  slug: payperwork-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-meta-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PayperAnswer Authentication
name_suffix: Authentication
oauth_flows: []
overview: PayperAnswer secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PayperAnswer
provider_slug: payperwork-app
scheme_count: 1
schemes:
- description: 'x402 v2 payment: base64 JSON PaymentPayload for one of the 402''s accepts. USDC on Base (eip155:8453). Scheme exact (EIP-3009, charges the quote) on every paid route; the chat route also offers upto (Permit2): the quote is a ceiling and the call settles at the price for the tokens actually used.'
  in: header
  name: x402
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/payperwork-app-openapi.yml
  type: apiKey
slug: payperwork-app-authentication
source_filename: payperwork-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/payperwork-app-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: 'x402 v2 payment: base64 JSON PaymentPayload for one of the 402''s accepts. USDC\n    on Base (eip155:8453). Scheme exact (EIP-3009, charges the quote) on every paid route; the\n    chat route also offers upto (Permit2): the quote is a ceiling and the call settles at the\n    price for the tokens actually used.'\n  sources:\n  - openapi/payperwork-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/payperwork-app/authentication/payperwork-app-authentication.yml
summary_line: apiKey · header x402 · 1 scheme
tags:
- Company
- AI
- Payments
- Tools
- AutonomousAgents
---
