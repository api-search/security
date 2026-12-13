---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: usaref-dev-alerts-api-openapi.yml
  format: yaml
  label: USAREF Alerts API
  slug: usaref-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-alerts-api-openapi.yml
- filename: usaref-dev-answers-api-openapi.yml
  format: yaml
  label: USAREF Answers API
  slug: usaref-dev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-answers-api-openapi.yml
- filename: usaref-dev-certified-api-openapi.yml
  format: yaml
  label: USAREF Certified API
  slug: usaref-dev-certified-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-certified-api-openapi.yml
- filename: usaref-dev-discovery-api-openapi.yml
  format: yaml
  label: USAREF Discovery API
  slug: usaref-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-discovery-api-openapi.yml
- filename: usaref-dev-free-api-openapi.yml
  format: yaml
  label: USAREF Free API
  slug: usaref-dev-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-free-api-openapi.yml
- filename: usaref-dev-jobs-api-openapi.yml
  format: yaml
  label: USAREF Jobs API
  slug: usaref-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-jobs-api-openapi.yml
- filename: usaref-dev-keys-api-openapi.yml
  format: yaml
  label: USAREF Keys API
  slug: usaref-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-keys-api-openapi.yml
- filename: usaref-dev-reference-data-api-openapi.yml
  format: yaml
  label: USAREF Reference data API
  slug: usaref-dev-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-reference-data-api-openapi.yml
- filename: usaref-dev-x402-sellers-api-openapi.yml
  format: yaml
  label: USAREF x402 sellers API
  slug: usaref-dev-x402-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-x402-sellers-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: USAREF Authentication
name_suffix: Authentication
oauth_flows: []
overview: USAREF secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: USAREF
provider_slug: usaref-dev
scheme_count: 3
schemes:
- description: x402 (USDC on Base). Call without this header, receive HTTP 402 carrying the price and payment details, then retry with the signed payment payload in X-PAYMENT. No signup, no account, no key. Per-operation prices are in the x-payment-info extension and at https://usaref.dev/pricing.
  in: header
  name: x402Payment
  parameter: X-PAYMENT
  sources:
  - openapi/usaref-dev-openapi.yml
  type: apiKey
- description: 'Prepaid credit bought by card (from $10) at https://usaref.dev/pricing, or a free key by email at https://usaref.dev/free-key (50 calls a day on answer endpoints, commercial use allowed). Send the key on every call. How the two payment rails charge: both rails charge the same US-dollar price per call. By card, prepaid credit is worth $0.001 per credit on the $10, $25 and $100 packs and each succes'
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/usaref-dev-openapi.yml
  type: apiKey
- description: 'x402 v2 (USDC on Base, network eip155:8453): call without payment, receive HTTP 402 with the v2 PAYMENT-REQUIRED challenge, retry with the signed payload in PAYMENT-SIGNATURE. The challenge is v2 only, so a client must read v2; X-PAYMENT is also accepted as the payment header. No signup, no key.'
  in: header
  name: x402
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/usaref-dev-openapi.yml
  type: apiKey
slug: usaref-dev-authentication
source_filename: usaref-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/usaref-dev-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402Payment\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: x402 (USDC on Base). Call without this header, receive HTTP 402 carrying the\n    price and payment details, then retry with the signed payment payload in X-PAYMENT. No signup,\n    no account, no key. Per-operation prices are in the x-payment-info extension and at https://usaref.dev/pricing.\n  sources:\n  - openapi/usaref-dev-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Prepaid credit bought by card (from $10) at https://usaref.dev/pricing, or a\n    free key by email at https://usaref.dev/free-key (50 calls a day on answer endpoints, commercial\n    use allowed). Send the key on every call. How the two payment rails charge: both rails charge\n    the same US-dollar price per call.\
  \ By card, prepaid credit is worth $0.001 per credit on\n    the $10, $25 and $100 packs and each succes'\n  sources:\n  - openapi/usaref-dev-openapi.yml\n- name: x402\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: 'x402 v2 (USDC on Base, network eip155:8453): call without payment, receive HTTP\n    402 with the v2 PAYMENT-REQUIRED challenge, retry with the signed payload in PAYMENT-SIGNATURE.\n    The challenge is v2 only, so a client must read v2; X-PAYMENT is also accepted as the payment\n    header. No signup, no key.'\n  sources:\n  - openapi/usaref-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/usaref-dev/authentication/usaref-dev-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Government
- Reference Data
- North America
---
