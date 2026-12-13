---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pagbank-accounts-api-openapi.yml
  format: yaml
  label: PagBank Accounts API
  slug: pagbank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-accounts-api-openapi.yml
- filename: pagbank-charges-api-openapi.yml
  format: yaml
  label: PagBank Charges API
  slug: pagbank-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-charges-api-openapi.yml
- filename: pagbank-checkout-api-openapi.yml
  format: yaml
  label: PagBank Checkout API
  slug: pagbank-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-checkout-api-openapi.yml
- filename: pagbank-connect-api-openapi.yml
  format: yaml
  label: PagBank Connect API
  slug: pagbank-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-connect-api-openapi.yml
- filename: pagbank-coupons-api-openapi.yml
  format: yaml
  label: PagBank Coupons API
  slug: pagbank-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-coupons-api-openapi.yml
- filename: pagbank-invoices-api-openapi.yml
  format: yaml
  label: PagBank Invoices API
  slug: pagbank-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-invoices-api-openapi.yml
- filename: pagbank-orders-api-openapi.yml
  format: yaml
  label: PagBank Orders API
  slug: pagbank-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-orders-api-openapi.yml
- filename: pagbank-plans-api-openapi.yml
  format: yaml
  label: PagBank Plans API
  slug: pagbank-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-plans-api-openapi.yml
- filename: pagbank-public-keys-api-openapi.yml
  format: yaml
  label: PagBank Public Keys API
  slug: pagbank-public-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-public-keys-api-openapi.yml
- filename: pagbank-refunds-api-openapi.yml
  format: yaml
  label: PagBank Refunds API
  slug: pagbank-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-refunds-api-openapi.yml
- filename: pagbank-subscribers-api-openapi.yml
  format: yaml
  label: PagBank Subscribers API
  slug: pagbank-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-subscribers-api-openapi.yml
- filename: pagbank-subscriptions-api-openapi.yml
  format: yaml
  label: PagBank Subscriptions API
  slug: pagbank-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-subscriptions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PagBank Authentication
name_suffix: Authentication
oauth_flows: []
overview: PagBank secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PagBank
provider_slug: pagbank
scheme_count: 1
schemes:
- bearerFormat: access_token
  description: 'PagBank access token issued via the developer portal (or via the

    Connect flow). Send as "Authorization: Bearer {ACCESS_TOKEN}". All

    requests must be HTTPS.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pagbank-accounts-api-openapi.yml
  - openapi/pagbank-charges-api-openapi.yml
  - openapi/pagbank-checkout-api-openapi.yml
  - openapi/pagbank-connect-api-openapi.yml
  - openapi/pagbank-coupons-api-openapi.yml
  - openapi/pagbank-invoices-api-openapi.yml
  - openapi/pagbank-orders-api-openapi.yml
  - openapi/pagbank-plans-api-openapi.yml
  - openapi/pagbank-public-keys-api-openapi.yml
  - openapi/pagbank-refunds-api-openapi.yml
  - openapi/pagbank-subscribers-api-openapi.yml
  - openapi/pagbank-subscriptions-api-openapi.yml
  type: http
slug: pagbank-authentication
source_filename: pagbank-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/pagbank-accounts-api-openapi.yml, openapi/pagbank-charges-api-openapi.yml, openapi/pagbank-checkout-api-openapi.yml,\n  openapi/pagbank-connect-api-openapi.yml, openapi/pagbank-coupons-api-openapi.yml, openapi/pagbank-invoices-api-openapi.yml,\n  openapi/pagbank-orders-api-openapi.yml, openapi/pagbank-plans-api-openapi.yml, openapi/pagbank-public-keys-api-openapi.yml,\n  openapi/pagbank-refunds-api-openapi.yml, openapi/pagbank-subscribers-api-openapi.yml, openapi/pagbank-subscriptions-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: access_token\n  description: |-\n    PagBank access token issued via the developer portal (or via the\n    Connect flow). Send as \"Authorization: Bearer {ACCESS_TOKEN}\". All\n    requests must be HTTPS.\n  sources:\n  - openapi/pagbank-accounts-api-openapi.yml\n  - openapi/pagbank-charges-api-openapi.yml\n  - openapi/pagbank-checkout-api-openapi.yml\n\
  \  - openapi/pagbank-connect-api-openapi.yml\n  - openapi/pagbank-coupons-api-openapi.yml\n  - openapi/pagbank-invoices-api-openapi.yml\n  - openapi/pagbank-orders-api-openapi.yml\n  - openapi/pagbank-plans-api-openapi.yml\n  - openapi/pagbank-public-keys-api-openapi.yml\n  - openapi/pagbank-refunds-api-openapi.yml\n  - openapi/pagbank-subscribers-api-openapi.yml\n  - openapi/pagbank-subscriptions-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pagbank/authentication/pagbank-authentication.yml
summary_line: http · 1 scheme
tags:
- Payments
- Digital Banking
- Brazil
- Pix
- Fintech
- E-Commerce
- Point-of-Sale
- Recurring Payments
- Boleto
---
