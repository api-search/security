---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wickedapi-com-ai-signals-api-openapi.yml
  format: yaml
  label: WickedAPI AI Signals API
  slug: wickedapi-com-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-ai-signals-api-openapi.yml
- filename: wickedapi-com-crypto-news-api-openapi.yml
  format: yaml
  label: WickedAPI Crypto News API
  slug: wickedapi-com-crypto-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-crypto-news-api-openapi.yml
- filename: wickedapi-com-defi-macro-data-api-openapi.yml
  format: yaml
  label: WickedAPI DeFi & Macro Data API
  slug: wickedapi-com-defi-macro-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-defi-macro-data-api-openapi.yml
- filename: wickedapi-com-derivatives-flow-api-openapi.yml
  format: yaml
  label: WickedAPI Derivatives & Flow API
  slug: wickedapi-com-derivatives-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-derivatives-flow-api-openapi.yml
- filename: wickedapi-com-earnings-calendar-api-openapi.yml
  format: yaml
  label: WickedAPI Earnings Calendar API
  slug: wickedapi-com-earnings-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-earnings-calendar-api-openapi.yml
- filename: wickedapi-com-keys-api-openapi.yml
  format: yaml
  label: WickedAPI Keys API
  slug: wickedapi-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-keys-api-openapi.yml
- filename: wickedapi-com-liquidations-api-openapi.yml
  format: yaml
  label: WickedAPI Liquidations API
  slug: wickedapi-com-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-liquidations-api-openapi.yml
- filename: wickedapi-com-markets-macro-api-openapi.yml
  format: yaml
  label: WickedAPI Markets & Macro API
  slug: wickedapi-com-markets-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-markets-macro-api-openapi.yml
- filename: wickedapi-com-meta-api-openapi.yml
  format: yaml
  label: WickedAPI Meta API
  slug: wickedapi-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-meta-api-openapi.yml
- filename: wickedapi-com-on-chain-api-openapi.yml
  format: yaml
  label: WickedAPI On Chain API
  slug: wickedapi-com-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-on-chain-api-openapi.yml
- filename: wickedapi-com-polymarket-api-openapi.yml
  format: yaml
  label: WickedAPI Polymarket API
  slug: wickedapi-com-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-polymarket-api-openapi.yml
- filename: wickedapi-com-price-indicators-api-openapi.yml
  format: yaml
  label: WickedAPI Price & Indicators API
  slug: wickedapi-com-price-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-price-indicators-api-openapi.yml
- filename: wickedapi-com-verdict-api-openapi.yml
  format: yaml
  label: WickedAPI Verdict API
  slug: wickedapi-com-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-verdict-api-openapi.yml
- filename: wickedapi-com-wallet-portfolio-api-openapi.yml
  format: yaml
  label: WickedAPI Wallet Portfolio API
  slug: wickedapi-com-wallet-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-wallet-portfolio-api-openapi.yml
- filename: wickedapi-com-web-search-api-openapi.yml
  format: yaml
  label: WickedAPI Web Search API
  slug: wickedapi-com-web-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-web-search-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WickedAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: WickedAPI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WickedAPI
provider_slug: wickedapi-com
scheme_count: 1
schemes:
- description: Free, rate-limited access.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/api.wickedapi.com-openapi.json
  type: apiKey
slug: wickedapi-com-authentication
source_filename: wickedapi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/api.wickedapi.com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Free, rate-limited access.\n  sources:\n  - openapi/api.wickedapi.com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wickedapi-com/authentication/wickedapi-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Autonomous Agents
- Market Data
- Token Safety
- Identity Verification
- Reputation
---
