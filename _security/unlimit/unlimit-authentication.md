---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unlimit-account-details-apms-api-openapi.yml
  format: yaml
  label: Unlimit Account details (APMs) API
  slug: unlimit-account-details-apms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-account-details-apms-api-openapi.yml
- filename: unlimit-authorization-api-openapi.yml
  format: yaml
  label: Unlimit Authorization API
  slug: unlimit-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-authorization-api-openapi.yml
- filename: unlimit-get-banks-apms-api-openapi.yml
  format: yaml
  label: Unlimit Get banks (APMs) API
  slug: unlimit-get-banks-apms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-get-banks-apms-api-openapi.yml
- filename: unlimit-invoices-api-openapi.yml
  format: yaml
  label: Unlimit Invoices API
  slug: unlimit-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-invoices-api-openapi.yml
- filename: unlimit-limits-api-openapi.yml
  format: yaml
  label: Unlimit Limits API
  slug: unlimit-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-limits-api-openapi.yml
- filename: unlimit-payment-authentication-api-openapi.yml
  format: yaml
  label: Unlimit Payment authentication API
  slug: unlimit-payment-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payment-authentication-api-openapi.yml
- filename: unlimit-payments-act-oft-api-openapi.yml
  format: yaml
  label: Unlimit Payments (ACT/OFT) API
  slug: unlimit-payments-act-oft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payments-act-oft-api-openapi.yml
- filename: unlimit-payments-cards-api-openapi.yml
  format: yaml
  label: Unlimit Payments (cards) API
  slug: unlimit-payments-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payments-cards-api-openapi.yml
- filename: unlimit-payouts-cards-api-openapi.yml
  format: yaml
  label: Unlimit Payouts (cards) API
  slug: unlimit-payouts-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payouts-cards-api-openapi.yml
- filename: unlimit-recurrings-api-openapi.yml
  format: yaml
  label: Unlimit Recurrings API
  slug: unlimit-recurrings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-recurrings-api-openapi.yml
- filename: unlimit-refunds-api-openapi.yml
  format: yaml
  label: Unlimit Refunds API
  slug: unlimit-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-refunds-api-openapi.yml
- filename: unlimit-reports-api-openapi.yml
  format: yaml
  label: Unlimit Reports API
  slug: unlimit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-reports-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Unlimit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unlimit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Unlimit
provider_slug: unlimit
scheme_count: 1
schemes:
- credentials: terminal ID, terminal password and callback secret, available in the Merchant Account under Settings -> Wallet settings -> Show credentials.
  description: 'Authentication: OAuth 2.0. Obtain an access token with your terminal credentials, then refresh it with the refresh token (access tokens are short-lived).'
  name: Terminal OAuth 2.0 token
  note: Token endpoint path taken from the provider Postman collection; not called by this pipeline.
  token_endpoint: /api/auth/token
  type: oauth2
slug: unlimit-authentication
source_filename: unlimit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Unlimit authentication\ngenerated: '2026-12-06'\nmethod: searched\nsource: https://www.unlimit.com/llms-full.txt\ndocs: https://integration.unlimit.com/api-reference\nschemes:\n- type: oauth2\n  name: Terminal OAuth 2.0 token\n  description: \"Authentication: OAuth 2.0. Obtain an access token with your terminal credentials, then refresh it with the refresh token (access tokens are short-lived).\"\n  token_endpoint: /api/auth/token\n  credentials: terminal ID, terminal password and callback secret, available in the Merchant Account under Settings -> Wallet settings -> Show credentials.\n  note: Token endpoint path taken from the provider Postman collection; not called by this pipeline.\n"
source_yaml_url: https://artifacts.apis.io/unlimit/authentication/unlimit-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Payments
- API Platform
- Global
- BaaS
- Payouts
- Card Payments
- Recurring Payments
---
