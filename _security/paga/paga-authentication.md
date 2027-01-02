---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: paga-business-api-openapi.yml
  format: yaml
  label: Paga Business API
  slug: paga-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-business-api-openapi.yml
- filename: paga-collect-api-openapi.yml
  format: yaml
  label: Paga Collect API
  slug: paga-collect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-collect-api-openapi.yml
- filename: paga-direct-debit-api-openapi.yml
  format: yaml
  label: Paga Direct Debit API
  slug: paga-direct-debit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-direct-debit-api-openapi.yml
- filename: paga-reference-api-openapi.yml
  format: yaml
  label: Paga Reference API
  slug: paga-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-reference-api-openapi.yml
- filename: paga-airtime-and-data-api-openapi.yml
  format: yaml
  label: Paga Airtime and data API
  slug: paga-airtime-and-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-airtime-and-data-api-openapi.yml
- filename: paga-bank-transfer-ach-wire-and-swift-api-openapi.yml
  format: yaml
  label: Paga Bank Transfer (ACH, Wire and Swift) API
  slug: paga-bank-transfer-ach-wire-and-swift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-bank-transfer-ach-wire-and-swift-api-openapi.yml
- filename: paga-bank-ussd-api-openapi.yml
  format: yaml
  label: Paga Bank USSD API
  slug: paga-bank-ussd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-bank-ussd-api-openapi.yml
- filename: paga-bill-payment-api-openapi.yml
  format: yaml
  label: Paga Bill payment API
  slug: paga-bill-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-bill-payment-api-openapi.yml
- filename: paga-checkout-api-openapi.yml
  format: yaml
  label: Paga Checkout API
  slug: paga-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-checkout-api-openapi.yml
- filename: paga-direct-debit-open-banking-api-openapi.yml
  format: yaml
  label: Paga Direct Debit (Open Banking) API
  slug: paga-direct-debit-open-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-direct-debit-open-banking-api-openapi.yml
- filename: paga-dynamic-virtual-account-api-openapi.yml
  format: yaml
  label: Paga Dynamic virtual account API
  slug: paga-dynamic-virtual-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-dynamic-virtual-account-api-openapi.yml
- filename: paga-money-transfer-api-openapi.yml
  format: yaml
  label: Paga Money transfer API
  slug: paga-money-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-money-transfer-api-openapi.yml
- filename: paga-paga-wallet-api-openapi.yml
  format: yaml
  label: Paga Paga Wallet API
  slug: paga-paga-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-paga-wallet-api-openapi.yml
- filename: paga-refunds-api-openapi.yml
  format: yaml
  label: Paga Refunds API
  slug: paga-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-refunds-api-openapi.yml
- filename: paga-subsidiary-accounts-api-openapi.yml
  format: yaml
  label: Paga Subsidiary Accounts API
  slug: paga-subsidiary-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-subsidiary-accounts-api-openapi.yml
- filename: paga-your-business-account-api-openapi.yml
  format: yaml
  label: Paga Your business account API
  slug: paga-your-business-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-your-business-account-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Paga Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paga secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Paga
provider_slug: paga
scheme_count: 4
schemes:
- description: Collect API and Direct Debit API use HTTP Basic authentication with base64(publicKey:secretKey), where publicKey is the account principal and secretKey is the account credential.
  name: basicAuth
  scheme: basic
  sources:
  - openapi/paga-business-api-openapi.yml
  - openapi/paga-collect-api-openapi.yml
  - openapi/paga-direct-debit-api-openapi.yml
  - openapi/paga-engine-openapi.yml
  - openapi/paga-reference-api-openapi.yml
  type: http
- description: Business API public key (principal / merchant public ID).
  in: header
  name: pagaPrincipal
  parameter: principal
  sources:
  - openapi/paga-business-api-openapi.yml
  - openapi/paga-collect-api-openapi.yml
  - openapi/paga-direct-debit-api-openapi.yml
  - openapi/paga-engine-openapi.yml
  - openapi/paga-reference-api-openapi.yml
  type: apiKey
- description: Business API secret key (credential / password).
  in: header
  name: pagaCredentials
  parameter: credentials
  sources:
  - openapi/paga-business-api-openapi.yml
  - openapi/paga-collect-api-openapi.yml
  - openapi/paga-direct-debit-api-openapi.yml
  - openapi/paga-engine-openapi.yml
  - openapi/paga-reference-api-openapi.yml
  type: apiKey
- description: SHA-512 hash of an operation-specific ordered concatenation of request parameters plus the account hash key. Required on every operation.
  in: header
  name: pagaHash
  parameter: hash
  sources:
  - openapi/paga-business-api-openapi.yml
  - openapi/paga-collect-api-openapi.yml
  - openapi/paga-direct-debit-api-openapi.yml
  - openapi/paga-reference-api-openapi.yml
  type: apiKey
slug: paga-authentication
source_filename: paga-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer-docs.paga.com/docs/authentication + openapi/paga-business-api-openapi.yml, openapi/paga-collect-api-openapi.yml,\n  openapi/paga-direct-debit-api-openapi.yml, openapi/paga-engine-openapi.yml, openapi/paga-reference-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: Collect API and Direct Debit API use HTTP Basic authentication with base64(publicKey:secretKey),\n    where publicKey is the account principal and secretKey is the account credential.\n  sources:\n  - openapi/paga-business-api-openapi.yml\n  - openapi/paga-collect-api-openapi.yml\n  - openapi/paga-direct-debit-api-openapi.yml\n  - openapi/paga-engine-openapi.yml\n  - openapi/paga-reference-api-openapi.yml\n- name: pagaPrincipal\n  type: apiKey\n  in: header\n  parameter: principal\n  description: Business API public key (principal / merchant\
  \ public ID).\n  sources:\n  - openapi/paga-business-api-openapi.yml\n  - openapi/paga-collect-api-openapi.yml\n  - openapi/paga-direct-debit-api-openapi.yml\n  - openapi/paga-engine-openapi.yml\n  - openapi/paga-reference-api-openapi.yml\n- name: pagaCredentials\n  type: apiKey\n  in: header\n  parameter: credentials\n  description: Business API secret key (credential / password).\n  sources:\n  - openapi/paga-business-api-openapi.yml\n  - openapi/paga-collect-api-openapi.yml\n  - openapi/paga-direct-debit-api-openapi.yml\n  - openapi/paga-engine-openapi.yml\n  - openapi/paga-reference-api-openapi.yml\n- name: pagaHash\n  type: apiKey\n  in: header\n  parameter: hash\n  description: SHA-512 hash of an operation-specific ordered concatenation of request parameters plus the account\n    hash key. Required on every operation.\n  sources:\n  - openapi/paga-business-api-openapi.yml\n  - openapi/paga-collect-api-openapi.yml\n  - openapi/paga-direct-debit-api-openapi.yml\n  - openapi/paga-reference-api-openapi.yml\n\
  docs: https://developer-docs.paga.com/docs/authentication\ndocs_summary:\n  http_basic: Most APIs use HTTP Basic. Only the Business API, on `mypaga.com`, uses credential headers.\n  basic_detail: '`-u` sends `Authorization: Basic base64(publicKey:secretKey)` for you.'\n  business_api: Send your public key and secret key as the `principal` and `credentials` headers, plus the `hash`\n    header.\n  request_signing: 'Every request needs a `hash` header: a SHA-512 hash of specific request values, in a set order,\n    followed by your hash key. Your hash key itself is never sent.'\n  environments: Keys from one environment won’t work in the other.\n  ip_whitelisting: Live server IP addresses must be whitelisted (https://developer-docs.paga.com/docs/ip-whitelisting).\n  oauth: Not used; no OAuth flow is documented for the merchant APIs.\n"
source_yaml_url: https://artifacts.apis.io/paga/authentication/paga-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Payments
- Mobile Money
- Fintech
- Collection
- Nigeria
---
