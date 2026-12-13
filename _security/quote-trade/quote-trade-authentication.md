---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: quote-trade-authenticated-trading-api-openapi.yml
  format: yaml
  label: Quote.Trade Authenticated Trading API
  slug: quote-trade-authenticated-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quote-trade/openapi/quote-trade-authenticated-trading-api-openapi.yml
- filename: quote-trade-public-market-data-api-openapi.yml
  format: yaml
  label: Quote.Trade Public Market Data API
  slug: quote-trade-public-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quote-trade/openapi/quote-trade-public-market-data-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Quote.Trade Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quote.Trade secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Quote.Trade
provider_slug: quote-trade
scheme_count: 2
schemes:
- description: Active Quote.Trade API key with trading permission.
  in: header
  name: ApiKeyHeader
  parameter: X-MBX-APIKEY
  sources:
  - openapi/quote-trade.openapi.yaml
  type: apiKey
- description: Lowercase or uppercase hexadecimal HMAC-SHA256 digest calculated with the API secret over the exact raw query plus exact request-body bytes.
  in: header
  name: SignatureHeader
  parameter: signature
  sources:
  - openapi/quote-trade.openapi.yaml
  type: apiKey
slug: quote-trade-authentication
source_filename: quote-trade-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/quote-trade.openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-MBX-APIKEY\n  description: Active Quote.Trade API key with trading permission.\n  sources:\n  - openapi/quote-trade.openapi.yaml\n- name: SignatureHeader\n  type: apiKey\n  in: header\n  parameter: signature\n  description: Lowercase or uppercase hexadecimal HMAC-SHA256 digest calculated with the API\n    secret over the exact raw query plus exact request-body bytes.\n  sources:\n  - openapi/quote-trade.openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/quote-trade/authentication/quote-trade-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Cryptocurrency
- Trading
- Dark pool
- Artificial Intelligence
- DeFi
---
