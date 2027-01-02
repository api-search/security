---
anonymous_access: false
api_key_in: []
api_specs:
- filename: perly-io-buyer-portal-api-openapi.yml
  format: yaml
  label: Perly Buyer portal API
  slug: perly-io-buyer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-buyer-portal-api-openapi.yml
- filename: perly-io-checkout-sessions-api-openapi.yml
  format: yaml
  label: Perly Checkout sessions API
  slug: perly-io-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-checkout-sessions-api-openapi.yml
- filename: perly-io-coupons-api-openapi.yml
  format: yaml
  label: Perly Coupons API
  slug: perly-io-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-coupons-api-openapi.yml
- filename: perly-io-credits-api-openapi.yml
  format: yaml
  label: Perly Credits API
  slug: perly-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-credits-api-openapi.yml
- filename: perly-io-customers-api-openapi.yml
  format: yaml
  label: Perly Customers API
  slug: perly-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-customers-api-openapi.yml
- filename: perly-io-entitlements-api-openapi.yml
  format: yaml
  label: Perly Entitlements API
  slug: perly-io-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-entitlements-api-openapi.yml
- filename: perly-io-events-api-openapi.yml
  format: yaml
  label: Perly Events API
  slug: perly-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-events-api-openapi.yml
- filename: perly-io-invoices-api-openapi.yml
  format: yaml
  label: Perly Invoices API
  slug: perly-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-invoices-api-openapi.yml
- filename: perly-io-license-keys-api-openapi.yml
  format: yaml
  label: Perly License keys API
  slug: perly-io-license-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-license-keys-api-openapi.yml
- filename: perly-io-payment-links-api-openapi.yml
  format: yaml
  label: Perly Payment links API
  slug: perly-io-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-payment-links-api-openapi.yml
- filename: perly-io-payments-api-openapi.yml
  format: yaml
  label: Perly Payments API
  slug: perly-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-payments-api-openapi.yml
- filename: perly-io-prices-api-openapi.yml
  format: yaml
  label: Perly Prices API
  slug: perly-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-prices-api-openapi.yml
- filename: perly-io-products-api-openapi.yml
  format: yaml
  label: Perly Products API
  slug: perly-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-products-api-openapi.yml
- filename: perly-io-receipts-api-openapi.yml
  format: yaml
  label: Perly Receipts API
  slug: perly-io-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-receipts-api-openapi.yml
- filename: perly-io-refunds-api-openapi.yml
  format: yaml
  label: Perly Refunds API
  slug: perly-io-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-refunds-api-openapi.yml
- filename: perly-io-subscriptions-api-openapi.yml
  format: yaml
  label: Perly Subscriptions API
  slug: perly-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-subscriptions-api-openapi.yml
- filename: perly-io-test-mode-api-openapi.yml
  format: yaml
  label: Perly Test mode API
  slug: perly-io-test-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-test-mode-api-openapi.yml
- filename: perly-io-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Perly Webhook endpoints API
  slug: perly-io-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perly-io/openapi/perly-io-webhook-endpoints-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Perly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Perly secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Perly
provider_slug: perly-io
scheme_count: 1
schemes:
- description: Your secret key, sk_test_… or sk_live_…. Never put it in a browser or an app.
  name: secretKey
  scheme: bearer
  sources:
  - openapi/perly-io-openapi.yml
  type: http
slug: perly-io-authentication
source_filename: perly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/perly-io-openapi.yml\n- https://pay.perly.io/docs/api.md\nsummary:\n  types:\n  - http\nschemes:\n- name: secretKey\n  type: http\n  scheme: bearer\n  description: Your secret key, sk_test_… or sk_live_…. Never put it in a browser or an app.\n  sources:\n  - openapi/perly-io-openapi.yml\ndocs: https://pay.perly.io/docs/api\nkey_prefixes:\n  test: sk_test_\n  live: sk_live_\n  webhook_secret: whsec_\nnotes:\n- The key decides the mode.\n- A key stops working when the team member who made it leaves or may no longer manage keys.\n- Restricted keys with scopes exist (Full or Restricted access, per https://pay.perly.io/docs/make.md).\n"
source_yaml_url: https://artifacts.apis.io/perly-io/authentication/perly-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Payments
- Cryptocurrency
- Bitcoin
- Stablecoins
- Crypto Payments
- Payment Gateway
- Webhook
- MCP
- AI Agents
- Subscription
---
