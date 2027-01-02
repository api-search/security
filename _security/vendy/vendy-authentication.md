---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vendy-auth-api-openapi.yml
  format: yaml
  label: Vendy Auth API
  slug: vendy-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-auth-api-openapi.yml
- filename: vendy-bank-api-openapi.yml
  format: yaml
  label: Vendy Bank API
  slug: vendy-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-bank-api-openapi.yml
- filename: vendy-banks-api-openapi.yml
  format: yaml
  label: Vendy Banks API
  slug: vendy-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-banks-api-openapi.yml
- filename: vendy-dedicated-accounts-api-openapi.yml
  format: yaml
  label: Vendy Dedicated Accounts API
  slug: vendy-dedicated-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-dedicated-accounts-api-openapi.yml
- filename: vendy-payout-account-api-openapi.yml
  format: yaml
  label: Vendy Payout Account API
  slug: vendy-payout-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payout-account-api-openapi.yml
- filename: vendy-payout-api-openapi.yml
  format: yaml
  label: Vendy Payout API
  slug: vendy-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payout-api-openapi.yml
- filename: vendy-payouts-api-openapi.yml
  format: yaml
  label: Vendy Payouts API
  slug: vendy-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payouts-api-openapi.yml
- filename: vendy-public-api-openapi.yml
  format: yaml
  label: Vendy Public API
  slug: vendy-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-public-api-openapi.yml
- filename: vendy-reversals-api-openapi.yml
  format: yaml
  label: Vendy Reversals API
  slug: vendy-reversals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-reversals-api-openapi.yml
- filename: vendy-subscription-api-openapi.yml
  format: yaml
  label: Vendy Subscription API
  slug: vendy-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-subscription-api-openapi.yml
- filename: vendy-transactions-api-openapi.yml
  format: yaml
  label: Vendy Transactions API
  slug: vendy-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-transactions-api-openapi.yml
- filename: vendy-transfers-api-openapi.yml
  format: yaml
  label: Vendy Transfers API
  slug: vendy-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-transfers-api-openapi.yml
- filename: vendy-wallet-transfers-api-openapi.yml
  format: yaml
  label: Vendy Wallet Transfers API
  slug: vendy-wallet-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-wallet-transfers-api-openapi.yml
- filename: vendy-wallets-api-openapi.yml
  format: yaml
  label: Vendy Wallets API
  slug: vendy-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-wallets-api-openapi.yml
- filename: vendy-webhooks-api-openapi.yml
  format: yaml
  label: Vendy Webhooks API
  slug: vendy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vendy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vendy secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vendy
provider_slug: vendy
scheme_count: 2
schemes:
- description: 'Merchant access key. Aliases accepted by the API: x-access-key, accesskey, access_key.'
  in: header
  name: AccessKey
  parameter: AccessKey
  sources:
  - openapi/vendy-core-openapi.yml
  - openapi/vendy-reversals-openapi.yml
  - openapi/vendy-subscription-openapi.yml
  - openapi/vendy-transfers-openapi.yml
  - openapi/vendy-wallet-transfers-openapi.yml
  type: apiKey
- description: 'Merchant secret key. Aliases accepted by the API: x-secret-key, secretkey, secret_key.'
  in: header
  name: SecretKey
  parameter: SecretKey
  sources:
  - openapi/vendy-core-openapi.yml
  - openapi/vendy-reversals-openapi.yml
  - openapi/vendy-subscription-openapi.yml
  - openapi/vendy-transfers-openapi.yml
  - openapi/vendy-wallet-transfers-openapi.yml
  type: apiKey
slug: vendy-authentication
source_filename: vendy-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://vendy.readme.io/reference/authorization-1\n- openapi/vendy-core-openapi.yml\n- openapi/vendy-reversals-openapi.yml\n- openapi/vendy-subscription-openapi.yml\n- openapi/vendy-transfers-openapi.yml\n- openapi/vendy-wallet-transfers-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: AccessKey\n  type: apiKey\n  in: header\n  parameter: AccessKey\n  description: 'Merchant access key. Aliases accepted by the API: x-access-key, accesskey, access_key.'\n  sources:\n  - openapi/vendy-core-openapi.yml\n  - openapi/vendy-reversals-openapi.yml\n  - openapi/vendy-subscription-openapi.yml\n  - openapi/vendy-transfers-openapi.yml\n  - openapi/vendy-wallet-transfers-openapi.yml\n- name: SecretKey\n  type: apiKey\n  in: header\n  parameter: SecretKey\n  description: 'Merchant secret key. Aliases accepted by the API: x-secret-key, secretkey, secret_key.'\n  sources:\n  - openapi/vendy-core-openapi.yml\n\
  \  - openapi/vendy-reversals-openapi.yml\n  - openapi/vendy-subscription-openapi.yml\n  - openapi/vendy-transfers-openapi.yml\n  - openapi/vendy-wallet-transfers-openapi.yml\ndocs: https://vendy.readme.io/reference/authorization-1\nnotes:\n- 'Send both keys as HTTP headers on every request: AccessKey and SecretKey. Do not use Bearer tokens or HTTP Basic Authentication.'\n- Permanent keys from Settings -> APIs in the Vendy dashboard; no token generation or refresh.\n- All requests must be sent server-to-server over HTTPS.\n- Keys belong to one business; Vendy ignores any businessId sent in the path, query or body.\n- 'Errors: 401 code 229 unknown AccessKey; 401 code 203 SecretKey mismatch; 403 code 342 missing permission; 403 code 386 endpoint does not accept API keys.'\n- GET /auth/status (verify-auth) checks a dashboard session token and does not support AccessKey/SecretKey.\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/vendy/authentication/vendy-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Payments
- Social Commerce
- Conversational Commerce
- Agentic Payments
- Virtual Accounts
- Payouts
- Subscription
- Fintech
- Nigeria
---
