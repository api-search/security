---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rheon-io-access-api-openapi.yml
  format: yaml
  label: Rheon Access API
  slug: rheon-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-access-api-openapi.yml
- filename: rheon-io-bridge-api-openapi.yml
  format: yaml
  label: Rheon Bridge API
  slug: rheon-io-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-bridge-api-openapi.yml
- filename: rheon-io-cards-api-openapi.yml
  format: yaml
  label: Rheon Cards API
  slug: rheon-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-cards-api-openapi.yml
- filename: rheon-io-customers-api-openapi.yml
  format: yaml
  label: Rheon Customers API
  slug: rheon-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-customers-api-openapi.yml
- filename: rheon-io-data-requests-api-openapi.yml
  format: yaml
  label: Rheon Data requests API
  slug: rheon-io-data-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-data-requests-api-openapi.yml
- filename: rheon-io-payments-api-openapi.yml
  format: yaml
  label: Rheon Payments API
  slug: rheon-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-payments-api-openapi.yml
- filename: rheon-io-pricing-api-openapi.yml
  format: yaml
  label: Rheon Pricing API
  slug: rheon-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-pricing-api-openapi.yml
- filename: rheon-io-virtual-accounts-api-openapi.yml
  format: yaml
  label: Rheon Virtual accounts API
  slug: rheon-io-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-virtual-accounts-api-openapi.yml
- filename: rheon-io-wallets-api-openapi.yml
  format: yaml
  label: Rheon Wallets API
  slug: rheon-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-wallets-api-openapi.yml
- filename: rheon-io-webhooks-api-openapi.yml
  format: yaml
  label: Rheon Webhooks API
  slug: rheon-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rheon-io/openapi/rheon-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Rheon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rheon secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rheon
provider_slug: rheon-io
scheme_count: 1
schemes:
- description: Partner API key (rk_...). A missing, unknown or revoked key answers `401 unauthorized`. Too many failed key checks in a minute (in total, or from one client where the deployment can tell clients apart) answer `429 rate_limited` with a `Retry-After` header and `retry.afterMs` before the key is checked, for any key that has not worked recently; a key that worked in the last 15 minutes is not held ba
  name: apiKey
  scheme: bearer
  sources:
  - openapi/rheon-io-openapi.json
  type: http
slug: rheon-io-authentication
source_filename: rheon-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/rheon-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: Partner API key (rk_...). A missing, unknown or revoked key answers `401 unauthorized`.\n    Too many failed key checks in a minute (in total, or from one client where the deployment\n    can tell clients apart) answer `429 rate_limited` with a `Retry-After` header and `retry.afterMs`\n    before the key is checked, for any key that has not worked recently; a key that worked in\n    the last 15 minutes is not held ba\n  sources:\n  - openapi/rheon-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rheon-io/authentication/rheon-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Fintech
- Stablecoin
- API
- Payments
- FrontierMarkets
---
