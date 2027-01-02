---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xpay-argus-api-openapi.yml
  format: yaml
  label: xPay Argus API
  slug: xpay-argus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-argus-api-openapi.yml
- filename: xpay-balance-api-openapi.yml
  format: yaml
  label: xPay Balance API
  slug: xpay-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-balance-api-openapi.yml
- filename: xpay-customer-api-openapi.yml
  format: yaml
  label: xPay Customer API
  slug: xpay-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-customer-api-openapi.yml
- filename: xpay-link-api-openapi.yml
  format: yaml
  label: xPay Link API
  slug: xpay-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-link-api-openapi.yml
- filename: xpay-payment-method-token-api-openapi.yml
  format: yaml
  label: xPay Payment Method Token API
  slug: xpay-payment-method-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-payment-method-token-api-openapi.yml
- filename: xpay-payments-api-openapi.yml
  format: yaml
  label: xPay Payments API
  slug: xpay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-payments-api-openapi.yml
- filename: xpay-setup-method-api-openapi.yml
  format: yaml
  label: xPay Setup Method API
  slug: xpay-setup-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-setup-method-api-openapi.yml
- filename: xpay-subscription-api-openapi.yml
  format: yaml
  label: xPay Subscription API
  slug: xpay-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-subscription-api-openapi.yml
- filename: xpay-webhook-api-openapi.yml
  format: yaml
  label: xPay Webhook API
  slug: xpay-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-webhook-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: xPay Authentication
name_suffix: Authentication
oauth_flows: []
overview: xPay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: xPay
provider_slug: xpay
scheme_count: 1
schemes:
- evidence: At xPay, we follow the Basic Auth RFC (RFC 7617) standard for authenticating requests made to our API.
  header: Authorization
  how_to_obtain: Go through Get Your Keys document to obtain your xPay authentication keys.
  location: header
  name: Basic Auth
  type: http-basic
slug: xpay-authentication
source_filename: xpay-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.xpaycheckout.com/developer-resources/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.xpaycheckout.com/developer-resources/authentication.md\nsources:\n- https://docs.xpaycheckout.com/developer-resources/authentication.md\n- https://docs.xpaycheckout.com/developer-resources/endpoints/customer/get-pm-tokens-for-customer.md\n- https://docs.xpaycheckout.com/developer-resources/endpoints/setup-method/get-payment-method-token.md\n- https://docs.xpaycheckout.com/developer-resources/webhooks/events/setupMethodEvents/payment_method_token_created.md\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: At xPay, we follow the Basic Auth RFC (RFC 7617) standard for authenticating requests made to our API.\n  location: header\n  header: Authorization\n  how_to_obtain: Go through Get Your Keys document to obtain your xPay authentication keys.\ndocs: https://docs.xpaycheckout.com/developer-resources/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/xpay/authentication/xpay-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Payment Gateway
- International Payments
- Cross-Border Payments
- Subscription
- Payment Links
- PCI DSS
- Fintech
---
