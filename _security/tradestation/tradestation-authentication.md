---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tradestation-streaming-asyncapi.yml
  format: yaml
  label: TradeStation Streaming API
  slug: tradestation-streaming
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/tradestation/asyncapi/tradestation-streaming-asyncapi.yml
- filename: tradestation-accounts-api-openapi.yml
  format: yaml
  label: TradeStation Accounts API
  slug: tradestation-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-accounts-api-openapi.yml
- filename: tradestation-market-data-api-openapi.yml
  format: yaml
  label: TradeStation Market Data API
  slug: tradestation-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-market-data-api-openapi.yml
- filename: tradestation-options-api-openapi.yml
  format: yaml
  label: TradeStation Options API
  slug: tradestation-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-options-api-openapi.yml
- filename: tradestation-order-execution-api-openapi.yml
  format: yaml
  label: TradeStation Order Execution API
  slug: tradestation-order-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-order-execution-api-openapi.yml
- filename: tradestation-reference-data-api-openapi.yml
  format: yaml
  label: TradeStation Reference Data API
  slug: tradestation-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-reference-data-api-openapi.yml
- filename: tradestation-brokerage-api-openapi.yml
  format: yaml
  label: TradeStation Brokerage API
  slug: tradestation-brokerage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-brokerage-api-openapi.yml
- filename: tradestation-marketdata-api-openapi.yml
  format: yaml
  label: TradeStation Marketdata API
  slug: tradestation-marketdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestation/openapi/tradestation-marketdata-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TradeStation Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: TradeStation secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: TradeStation
provider_slug: tradestation
scheme_count: 1
schemes:
- description: OAuth 2.0 authorization code flow for accessing TradeStation API resources. Requires user authorization and supports token refresh.
  flows:
  - authorizationUrl: https://signin.tradestation.com/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://signin.tradestation.com/oauth/token
  name: oauth2AuthCode
  sources:
  - openapi/tradestation-api-openapi.yml
  type: oauth2
slug: tradestation-authentication
source_filename: tradestation-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/tradestation-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2AuthCode\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://signin.tradestation.com/authorize\n    tokenUrl: https://signin.tradestation.com/oauth/token\n    scopes: 3\n  description: OAuth 2.0 authorization code flow for accessing TradeStation API resources. Requires\n    user authorization and supports token refresh.\n  sources:\n  - openapi/tradestation-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tradestation/authentication/tradestation-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Brokerage
- Cryptocurrency
- Finance
- Futures
- Market Data
- Options
- Stocks
- Trading
- Financial Services
---
