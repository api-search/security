---
anonymous_access: false
api_key_in: []
api_specs:
- filename: one-inch-balance-api-openapi.yml
  format: yaml
  label: 1inch Balance API
  slug: one-inch-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-balance-api-openapi.yml
- filename: one-inch-orderbook-api-openapi.yml
  format: yaml
  label: 1inch Orderbook API
  slug: one-inch-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-orderbook-api-openapi.yml
- filename: one-inch-portfolio-api-openapi.yml
  format: yaml
  label: 1inch Portfolio API
  slug: one-inch-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-portfolio-api-openapi.yml
- filename: one-inch-spotprice-api-openapi.yml
  format: yaml
  label: 1inch SpotPrice API
  slug: one-inch-spotprice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-spotprice-api-openapi.yml
- filename: one-inch-swap-api-openapi.yml
  format: yaml
  label: 1inch Swap API
  slug: one-inch-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-swap-api-openapi.yml
- filename: one-inch-token-api-openapi.yml
  format: yaml
  label: 1inch Token API
  slug: one-inch-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-token-api-openapi.yml
- filename: one-inch-gas-price-api-openapi.yml
  format: yaml
  label: 1inch Gas Price API
  slug: one-inch-gas-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-gas-price-api-openapi.yml
- filename: one-inch-approve-api-openapi.yml
  format: yaml
  label: 1inch Approve API
  slug: one-inch-approve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-approve-api-openapi.yml
- filename: one-inch-info-api-openapi.yml
  format: yaml
  label: 1inch Info API
  slug: one-inch-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-info-api-openapi.yml
- filename: one-inch-limit-order-v3-api-openapi.yml
  format: yaml
  label: 1inch Limit Order V3 API
  slug: one-inch-limit-order-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-limit-order-v3-api-openapi.yml
- filename: one-inch-tokens-api-openapi.yml
  format: yaml
  label: 1inch Tokens API
  slug: one-inch-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-tokens-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: 1inch Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1inch secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 1inch
provider_slug: one-inch
scheme_count: 1
schemes:
- description: 'API key issued from https://portal.1inch.dev passed as

    `Authorization: Bearer <token>`.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/one-inch-openapi.yml
  type: http
slug: one-inch-authentication
source_filename: one-inch-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/one-inch-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: |-\n    API key issued from https://portal.1inch.dev passed as\n    `Authorization: Bearer <token>`.\n  sources:\n  - openapi/one-inch-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/one-inch/authentication/one-inch-authentication.yml
summary_line: http · 1 scheme
tags:
- Web3
- DeFi
- Decentralized Exchange
- Aggregator
- Swap
- Multi-Chain
- Limit Orders
- Fusion
- Cross-Chain
---
