---
anonymous_access: false
api_key_in: []
api_specs:
- filename: grey-developer-api-openapi.yml
  format: yaml
  label: Grey Developer API
  slug: grey-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-developer-api-openapi.yml
- filename: grey-reference-data-api-openapi.yml
  format: yaml
  label: Grey Reference Data API
  slug: grey-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-reference-data-api-openapi.yml
- filename: grey-sandbox-api-openapi.yml
  format: yaml
  label: Grey Sandbox API
  slug: grey-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-sandbox-api-openapi.yml
- filename: grey-transactions-api-openapi.yml
  format: yaml
  label: Grey Transactions API
  slug: grey-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-transactions-api-openapi.yml
- filename: grey-wallets-api-openapi.yml
  format: yaml
  label: Grey Wallets API
  slug: grey-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-wallets-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Grey Authentication
name_suffix: Authentication
oauth_flows: []
overview: Grey secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Grey
provider_slug: grey
scheme_count: 2
schemes:
- description: 'API key issued from the Grey Finance dashboard.

    Pass it as `Authorization: Bearer <your_api_key>`.'
  header: Authorization
  in: header
  issuance: Generated in the Grey Finance business dashboard under "Integrations > API keys"; the key is shown only once.
  key_prefixes:
    public_key: gbpk_
    secret_key: gbsk_
  name: BearerAPIKey
  scheme: bearer
  sources:
  - openapi/grey-openapi.yml
  - https://businessapi.grey.co/docs/openapi.json
  type: http
  used_by: all money-movement, balance, rate, Grey Tag and transaction endpoints
- bearerFormat: JWT
  description: 'Dashboard session token (JWT). Used for developer management

    endpoints (API keys, webhooks).'
  name: BearerJWT
  scheme: bearer
  sources:
  - https://businessapi.grey.co/docs/openapi.json
  type: http
  used_by:
  - createAPIKey
  - createWebhook
slug: grey-authentication
source_filename: grey-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://businessapi.grey.co/docs/openapi.json\ndocs: https://businessapi.grey.co/docs\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAPIKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: |-\n    API key issued from the Grey Finance dashboard.\n    Pass it as `Authorization: Bearer <your_api_key>`.\n  key_prefixes:\n    public_key: gbpk_\n    secret_key: gbsk_\n  issuance: 'Generated in the Grey Finance business dashboard under \"Integrations > API keys\"; the key is shown only once.'\n  used_by: all money-movement, balance, rate, Grey Tag and transaction endpoints\n  sources:\n  - openapi/grey-openapi.yml\n  - https://businessapi.grey.co/docs/openapi.json\n- name: BearerJWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: |-\n    Dashboard session token (JWT). Used for developer management\n    endpoints (API keys, webhooks).\n  used_by:\n  - createAPIKey\n\
  \  - createWebhook\n  sources:\n  - https://businessapi.grey.co/docs/openapi.json\nwebhook_signing:\n  header: X-Webhook-Signature\n  algorithm: HMAC-SHA256\n  format: sha256=<hex digest of raw body, keyed with the webhook secret>\naccess_requirements: Open a Grey Business account and complete business verification (KYB), then generate an API key from the dashboard.\naccess_source: https://grey.co/business/api\nnote: No OAuth 2.0 or OpenID Connect is documented, so no scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/grey/authentication/grey-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Fintech
- Payments
- Cross-Border Payments
- Money Transfer
- Multi-Currency Accounts
- Payouts
- Stablecoins
- Virtual Cards
- Africa
---
