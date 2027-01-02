---
anonymous_access: false
api_key_in: []
api_specs:
- filename: acquired-com-account-updater-api-openapi.yml
  format: yaml
  label: Acquired Account Updater API
  slug: acquired-com-account-updater-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-account-updater-api-openapi.yml
- filename: acquired-com-authentication-api-openapi.yml
  format: yaml
  label: Acquired Authentication API
  slug: acquired-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-authentication-api-openapi.yml
- filename: acquired-com-cards-api-openapi.yml
  format: yaml
  label: Acquired Cards API
  slug: acquired-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-cards-api-openapi.yml
- filename: acquired-com-components-api-openapi.yml
  format: yaml
  label: Acquired Components API
  slug: acquired-com-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-components-api-openapi.yml
- filename: acquired-com-coupons-api-openapi.yml
  format: yaml
  label: Acquired Coupons API
  slug: acquired-com-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-coupons-api-openapi.yml
- filename: acquired-com-customers-api-openapi.yml
  format: yaml
  label: Acquired Customers API
  slug: acquired-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-customers-api-openapi.yml
- filename: acquired-com-direct-debit-api-openapi.yml
  format: yaml
  label: Acquired Direct Debit API
  slug: acquired-com-direct-debit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-direct-debit-api-openapi.yml
- filename: acquired-com-faster-payments-api-openapi.yml
  format: yaml
  label: Acquired Faster Payments API
  slug: acquired-com-faster-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-faster-payments-api-openapi.yml
- filename: acquired-com-hosted-checkout-api-openapi.yml
  format: yaml
  label: Acquired Hosted Checkout API
  slug: acquired-com-hosted-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-hosted-checkout-api-openapi.yml
- filename: acquired-com-pay-by-bank-api-openapi.yml
  format: yaml
  label: Acquired Pay by Bank API
  slug: acquired-com-pay-by-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-pay-by-bank-api-openapi.yml
- filename: acquired-com-payment-methods-api-openapi.yml
  format: yaml
  label: Acquired Payment Methods API
  slug: acquired-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-payment-methods-api-openapi.yml
- filename: acquired-com-payments-api-openapi.yml
  format: yaml
  label: Acquired Payments API
  slug: acquired-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-payments-api-openapi.yml
- filename: acquired-com-payouts-api-openapi.yml
  format: yaml
  label: Acquired Payouts API
  slug: acquired-com-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-payouts-api-openapi.yml
- filename: acquired-com-reports-api-openapi.yml
  format: yaml
  label: Acquired Reports API
  slug: acquired-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-reports-api-openapi.yml
- filename: acquired-com-retry-engine-api-openapi.yml
  format: yaml
  label: Acquired Retry Engine API
  slug: acquired-com-retry-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-retry-engine-api-openapi.yml
- filename: acquired-com-subscription-bills-api-openapi.yml
  format: yaml
  label: Acquired Subscription Bills API
  slug: acquired-com-subscription-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-subscription-bills-api-openapi.yml
- filename: acquired-com-subscriptions-api-openapi.yml
  format: yaml
  label: Acquired Subscriptions API
  slug: acquired-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-subscriptions-api-openapi.yml
- filename: acquired-com-tools-api-openapi.yml
  format: yaml
  label: Acquired Tools API
  slug: acquired-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-tools-api-openapi.yml
- filename: acquired-com-transactions-api-openapi.yml
  format: yaml
  label: Acquired Transactions API
  slug: acquired-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-transactions-api-openapi.yml
- filename: acquired-com-variable-recurring-payments-api-openapi.yml
  format: yaml
  label: Acquired Variable Recurring Payments API
  slug: acquired-com-variable-recurring-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-variable-recurring-payments-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Acquired Authentication
name_suffix: Authentication
oauth_flows: []
overview: Acquired secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Acquired
provider_slug: acquired-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: token
  scheme: bearer
  sources:
  - openapi/acquired-com-api-openapi.yml
  - openapi/acquired-com-billing-service-api-openapi.yml
  type: http
slug: acquired-com-authentication
source_filename: acquired-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource:\n- https://docs.acquired.com/docs/authentication-3.md\n- openapi/acquired-com-api-openapi.yml\n- openapi/acquired-com-billing-service-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: token\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/acquired-com-api-openapi.yml\n  - openapi/acquired-com-billing-service-api-openapi.yml\ndocs: https://docs.acquired.com/docs/authentication-3\nflow:\n  type: client-credentials (app_id + app_key)\n  token_endpoint_documented: 'https://api.acquired.com/v1/login (test: https://test-api.acquired.com/v1/login)'\n  credentials_location: Hub > Settings > API Access\n  constraints:\n  - /login only accepts requests from IPv4 addresses\n  - separate keys per environment\n  note: Read from the docs only; the login endpoint was not called.\nwebhook_integrity:\n  mechanism: Hash header, HMAC_SHA256 with signing key (Webhook-Version 2)\n  docs: https://docs.acquired.com/docs/signing-keys\n"
source_yaml_url: https://artifacts.apis.io/acquired-com/authentication/acquired-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Payments
- Recurring payments
- Subscription billing
- Developers
- Partnerships
- Open Banking
- Direct Debit
- Card Payments
---
