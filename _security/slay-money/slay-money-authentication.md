---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slay-money-account-api-openapi.yml
  format: yaml
  label: Slay Money Account API
  slug: slay-money-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-account-api-openapi.yml
- filename: slay-money-deposits-api-openapi.yml
  format: yaml
  label: Slay Money Deposits API
  slug: slay-money-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-deposits-api-openapi.yml
- filename: slay-money-identity-provider-api-openapi.yml
  format: yaml
  label: Slay Money Identity provider API
  slug: slay-money-identity-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-identity-provider-api-openapi.yml
- filename: slay-money-market-data-api-openapi.yml
  format: yaml
  label: Slay Money Market data API
  slug: slay-money-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-market-data-api-openapi.yml
- filename: slay-money-markets-api-openapi.yml
  format: yaml
  label: Slay Money Markets API
  slug: slay-money-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-markets-api-openapi.yml
- filename: slay-money-platform-api-openapi.yml
  format: yaml
  label: Slay Money Platform API
  slug: slay-money-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-platform-api-openapi.yml
- filename: slay-money-polymarket-api-openapi.yml
  format: yaml
  label: Slay Money Polymarket API
  slug: slay-money-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-polymarket-api-openapi.yml
- filename: slay-money-sign-in-api-openapi.yml
  format: yaml
  label: Slay Money Sign In API
  slug: slay-money-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-sign-in-api-openapi.yml
- filename: slay-money-social-api-openapi.yml
  format: yaml
  label: Slay Money Social API
  slug: slay-money-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-social-api-openapi.yml
- filename: slay-money-trading-api-openapi.yml
  format: yaml
  label: Slay Money Trading API
  slug: slay-money-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-trading-api-openapi.yml
- filename: slay-money-wallet-api-openapi.yml
  format: yaml
  label: Slay Money Wallet API
  slug: slay-money-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-wallet-api-openapi.yml
- filename: slay-money-withdrawals-api-openapi.yml
  format: yaml
  label: Slay Money Withdrawals API
  slug: slay-money-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-withdrawals-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Slay Money Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slay Money secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Slay Money
provider_slug: slay-money
scheme_count: 1
schemes:
- description: A session token from `/auth/verify` or `/auth/social`.
  name: bearer
  scheme: bearer
  sources:
  - openapi/slay-money-openapi.json
  type: http
slug: slay-money-authentication
source_filename: slay-money-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: derived\nsource: openapi/slay-money-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A session token from `/auth/verify` or `/auth/social`.\n  sources:\n  - openapi/slay-money-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/slay-money/authentication/slay-money-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Prediction-Market
- Cryptocurrency
- Trading
---
