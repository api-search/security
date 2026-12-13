---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pinkwallet-com-balances-api-openapi.yml
  format: yaml
  label: PinkWallet Balances API
  slug: pinkwallet-com-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-balances-api-openapi.yml
- filename: pinkwallet-com-bank-accounts-api-openapi.yml
  format: yaml
  label: PinkWallet Bank Accounts API
  slug: pinkwallet-com-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-bank-accounts-api-openapi.yml
- filename: pinkwallet-com-buy-crypto-api-openapi.yml
  format: yaml
  label: PinkWallet Buy Crypto API
  slug: pinkwallet-com-buy-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-buy-crypto-api-openapi.yml
- filename: pinkwallet-com-convert-api-openapi.yml
  format: yaml
  label: PinkWallet Convert API
  slug: pinkwallet-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-convert-api-openapi.yml
- filename: pinkwallet-com-payment-links-api-openapi.yml
  format: yaml
  label: PinkWallet Payment Links API
  slug: pinkwallet-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-payment-links-api-openapi.yml
- filename: pinkwallet-com-transactions-api-openapi.yml
  format: yaml
  label: PinkWallet Transactions API
  slug: pinkwallet-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-transactions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PinkWallet Authentication
name_suffix: Authentication
oauth_flows: []
overview: PinkWallet secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PinkWallet
provider_slug: pinkwallet-com
scheme_count: 1
schemes:
- bearerFormat: pk_live_ / pk_test_
  description: Pass your secret API key as a bearer token. Write operations are additionally HMAC-signed via X-PW-Signature.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pinkwallet-com-openapi.json
  type: http
slug: pinkwallet-com-authentication
source_filename: pinkwallet-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pinkwallet-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: pk_live_ / pk_test_\n  description: Pass your secret API key as a bearer token. Write operations are additionally\n    HMAC-signed via X-PW-Signature.\n  sources:\n  - openapi/pinkwallet-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pinkwallet-com/authentication/pinkwallet-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Fintech
- Banking
- Payments
- Artificial Intelligence
- Cryptocurrency
---
