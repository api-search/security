---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: stockmarketscan-com-health-api-openapi.yml
  format: yaml
  label: StockMarketScan Health API
  slug: stockmarketscan-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-health-api-openapi.yml
- filename: stockmarketscan-com-market-breadth-api-openapi.yml
  format: yaml
  label: StockMarketScan Market Breadth API
  slug: stockmarketscan-com-market-breadth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-market-breadth-api-openapi.yml
- filename: stockmarketscan-com-options-flow-api-openapi.yml
  format: yaml
  label: StockMarketScan Options Flow API
  slug: stockmarketscan-com-options-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-options-flow-api-openapi.yml
- filename: stockmarketscan-com-patterns-api-openapi.yml
  format: yaml
  label: StockMarketScan Patterns API
  slug: stockmarketscan-com-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-patterns-api-openapi.yml
- filename: stockmarketscan-com-screeners-api-openapi.yml
  format: yaml
  label: StockMarketScan Screeners API
  slug: stockmarketscan-com-screeners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-screeners-api-openapi.yml
- filename: stockmarketscan-com-search-api-openapi.yml
  format: yaml
  label: StockMarketScan Search API
  slug: stockmarketscan-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-search-api-openapi.yml
- filename: stockmarketscan-com-stock-data-api-openapi.yml
  format: yaml
  label: StockMarketScan Stock Data API
  slug: stockmarketscan-com-stock-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-stock-data-api-openapi.yml
- filename: stockmarketscan-com-trends-api-openapi.yml
  format: yaml
  label: StockMarketScan Trends API
  slug: stockmarketscan-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-trends-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: StockMarketScan Authentication
name_suffix: Authentication
oauth_flows: []
overview: StockMarketScan secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StockMarketScan
provider_slug: stockmarketscan-com
scheme_count: 3
schemes:
- description: 'Generate at https://stockmarketscan.com/settings (Pro or Enterprise plan).

    Format `sms_...`. MCP connector tokens (`mct_...`) are accepted too.

    Accounts with no active plan are rejected with 403 FREE_TIER_NOT_ALLOWED,

    Basic accounts with 403 TIER_UPGRADE_REQUIRED.'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/stockmarketscan-com-openapi.json
  type: apiKey
- description: 'The same `sms_...` key or `mct_...` token as `Authorization: Bearer <key>`. `X-API-Key` wins if both are sent.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/stockmarketscan-com-openapi.json
  type: http
- description: 'RapidAPI consumer key, issued by RapidAPI on subscription. Send

    together with `X-RapidAPI-Host: stockmarketscan.com`. Pro-tier access.'
  in: header
  name: RapidApiKey
  parameter: X-RapidAPI-Key
  sources:
  - openapi/stockmarketscan-com-openapi.json
  type: apiKey
slug: stockmarketscan-com-authentication
source_filename: stockmarketscan-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/stockmarketscan-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: |-\n    Generate at https://stockmarketscan.com/settings (Pro or Enterprise plan).\n    Format `sms_...`. MCP connector tokens (`mct_...`) are accepted too.\n    Accounts with no active plan are rejected with 403 FREE_TIER_NOT_ALLOWED,\n    Basic accounts with 403 TIER_UPGRADE_REQUIRED.\n  sources:\n  - openapi/stockmarketscan-com-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'The same `sms_...` key or `mct_...` token as `Authorization: Bearer <key>`.\n    `X-API-Key` wins if both are sent.'\n  sources:\n  - openapi/stockmarketscan-com-openapi.json\n- name: RapidApiKey\n  type: apiKey\n  in: header\n  parameter: X-RapidAPI-Key\n  description: |-\n    RapidAPI consumer key, issued by RapidAPI\
  \ on subscription. Send\n    together with `X-RapidAPI-Host: stockmarketscan.com`. Pro-tier access.\n  sources:\n  - openapi/stockmarketscan-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stockmarketscan-com/authentication/stockmarketscan-com-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Finance
- Stock Screening
- Data
- Analytics
- Investment
---
