---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: u-cash-account-api-openapi.yml
  format: yaml
  label: U.CASH Account API
  slug: u-cash-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-account-api-openapi.yml
- filename: u-cash-buy-api-openapi.yml
  format: yaml
  label: U.CASH Buy API
  slug: u-cash-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-buy-api-openapi.yml
- filename: u-cash-catalog-api-openapi.yml
  format: yaml
  label: U.CASH Catalog API
  slug: u-cash-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-catalog-api-openapi.yml
- filename: u-cash-prime-api-openapi.yml
  format: yaml
  label: U.CASH Prime API
  slug: u-cash-prime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-prime-api-openapi.yml
- filename: u-cash-sell-402-api-openapi.yml
  format: yaml
  label: U.CASH Sell (402) API
  slug: u-cash-sell-402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-sell-402-api-openapi.yml
- filename: u-cash-storefront-api-openapi.yml
  format: yaml
  label: U.CASH Storefront API
  slug: u-cash-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-storefront-api-openapi.yml
- filename: u-cash-subagents-api-openapi.yml
  format: yaml
  label: U.CASH Subagents API
  slug: u-cash-subagents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-subagents-api-openapi.yml
- filename: u-cash-ucp-api-openapi.yml
  format: yaml
  label: U.CASH UCP API
  slug: u-cash-ucp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/u-cash/openapi/u-cash-ucp-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: U.CASH Authentication
name_suffix: Authentication
oauth_flows: []
overview: U.CASH secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: U.CASH
provider_slug: u-cash
scheme_count: 1
schemes:
- description: The api_key from POST /v1/signup.
  in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/agents-u.cash-openapi.json
  type: apiKey
slug: u-cash-authentication
source_filename: u-cash-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/agents-u.cash-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: The api_key from POST /v1/signup.\n  sources:\n  - openapi/agents-u.cash-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/u-cash/authentication/u-cash-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Payments
- Cryptocurrency
- DeFi
- Tokenization
---
