---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ceadigital-io-billing-api-openapi.yml
  format: yaml
  label: CEA Digital Billing API
  slug: ceadigital-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceadigital-io/openapi/ceadigital-io-billing-api-openapi.yml
- filename: ceadigital-io-health-api-openapi.yml
  format: yaml
  label: CEA Digital Health API
  slug: ceadigital-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceadigital-io/openapi/ceadigital-io-health-api-openapi.yml
- filename: ceadigital-io-tools-api-openapi.yml
  format: yaml
  label: CEA Digital Tools API
  slug: ceadigital-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceadigital-io/openapi/ceadigital-io-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: CEA Digital Authentication
name_suffix: Authentication
oauth_flows: []
overview: CEA Digital secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CEA Digital
provider_slug: ceadigital-io
scheme_count: 3
schemes:
- bearerFormat: cea_live_<JWT>
  description: Persistent Unified Key (`cea_live_...`) from https://ceadigital.io/tools
  name: UnifiedBearerKey
  scheme: bearer
  sources:
  - openapi/ceadigital-io-openapi.yml
  type: http
- description: Stripe Machine Payments Protocol (MPP) Shared Payment Token (`spt_...`)
  in: header
  name: StripeMPPToken
  parameter: X-Stripe-MPP-Token
  sources:
  - openapi/ceadigital-io-openapi.yml
  type: apiKey
- description: Coinbase x402 Base L2 USDC micropayment signature
  in: header
  name: X402PaymentSignature
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/ceadigital-io-openapi.yml
  type: apiKey
slug: ceadigital-io-authentication
source_filename: ceadigital-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/ceadigital-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: UnifiedBearerKey\n  type: http\n  scheme: bearer\n  bearerFormat: cea_live_<JWT>\n  description: Persistent Unified Key (`cea_live_...`) from https://ceadigital.io/tools\n  sources:\n  - openapi/ceadigital-io-openapi.yml\n- name: StripeMPPToken\n  type: apiKey\n  in: header\n  parameter: X-Stripe-MPP-Token\n  description: Stripe Machine Payments Protocol (MPP) Shared Payment Token (`spt_...`)\n  sources:\n  - openapi/ceadigital-io-openapi.yml\n- name: X402PaymentSignature\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: Coinbase x402 Base L2 USDC micropayment signature\n  sources:\n  - openapi/ceadigital-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ceadigital-io/authentication/ceadigital-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Websites
- Operations apps
- Small service businesses
- Field & lawn crews
- Legal & advisory
- Appointment studios
- Multi‑Site Operations
---
