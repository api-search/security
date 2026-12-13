---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shieldz-cash-invoices-api-openapi.yml
  format: yaml
  label: Shieldz Invoices API
  slug: shieldz-cash-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shieldz-cash/openapi/shieldz-cash-invoices-api-openapi.yml
- filename: shieldz-cash-payment-links-api-openapi.yml
  format: yaml
  label: Shieldz Payment links API
  slug: shieldz-cash-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shieldz-cash/openapi/shieldz-cash-payment-links-api-openapi.yml
- filename: shieldz-cash-prices-api-openapi.yml
  format: yaml
  label: Shieldz Prices API
  slug: shieldz-cash-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shieldz-cash/openapi/shieldz-cash-prices-api-openapi.yml
- filename: shieldz-cash-products-api-openapi.yml
  format: yaml
  label: Shieldz Products API
  slug: shieldz-cash-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shieldz-cash/openapi/shieldz-cash-products-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Shieldz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shieldz secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Shieldz
provider_slug: shieldz-cash
scheme_count: 1
schemes:
- description: 'API key: sk_live_… or sk_test_…'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/shieldz-cash-openapi.json
  type: http
slug: shieldz-cash-authentication
source_filename: shieldz-cash-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/shieldz-cash-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key: sk_live_… or sk_test_…'\n  sources:\n  - openapi/shieldz-cash-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/shieldz-cash/authentication/shieldz-cash-authentication.yml
summary_line: http · 1 scheme
tags:
- Crypto Payments
- Non-custodial
- Payment Gateway
- Checkout
- Stablecoin Settlement
---
