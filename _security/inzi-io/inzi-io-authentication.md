---
anonymous_access: false
api_key_in: []
api_specs:
- filename: inzi-io-merchant-api-openapi.yml
  format: yaml
  label: inzi Merchant API
  slug: inzi-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inzi-io/openapi/inzi-io-merchant-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: inzi Authentication
name_suffix: Authentication
oauth_flows: []
overview: inzi secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: inzi
provider_slug: inzi-io
scheme_count: 1
schemes:
- bearerFormat: sk_live_… | sk_test_…
  description: 'Merchant API key from the dashboard, sent as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/inzi-io-merchant-api-openapi.yml
  type: http
slug: inzi-io-authentication
source_filename: inzi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/inzi-io-merchant-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: sk_live_… | sk_test_…\n  description: 'Merchant API key from the dashboard, sent as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/inzi-io-merchant-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/inzi-io/authentication/inzi-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Payments
- Stablecoins
- Cryptocurrency
- Invoicing
- Payment Links
- Webhook
- x402
---
