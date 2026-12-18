---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: caplight-com-companies-api-openapi.yml
  format: yaml
  label: Caplight Companies API
  slug: caplight-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-companies-api-openapi.yml
- filename: caplight-com-company-api-openapi.yml
  format: yaml
  label: Caplight Company API
  slug: caplight-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-company-api-openapi.yml
- filename: caplight-com-company-details-api-openapi.yml
  format: yaml
  label: Caplight Company Details API
  slug: caplight-com-company-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-company-details-api-openapi.yml
- filename: caplight-com-company-filings-api-openapi.yml
  format: yaml
  label: Caplight Company Filings API
  slug: caplight-com-company-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-company-filings-api-openapi.yml
- filename: caplight-com-company-lookup-api-openapi.yml
  format: yaml
  label: Caplight Company Lookup API
  slug: caplight-com-company-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-company-lookup-api-openapi.yml
- filename: caplight-com-composite-index-api-openapi.yml
  format: yaml
  label: Caplight Composite Index API
  slug: caplight-com-composite-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-composite-index-api-openapi.yml
- filename: caplight-com-comps-api-openapi.yml
  format: yaml
  label: Caplight Comps API
  slug: caplight-com-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-comps-api-openapi.yml
- filename: caplight-com-financials-api-openapi.yml
  format: yaml
  label: Caplight Financials API
  slug: caplight-com-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-financials-api-openapi.yml
- filename: caplight-com-fund-marks-api-openapi.yml
  format: yaml
  label: Caplight Fund Marks API
  slug: caplight-com-fund-marks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-fund-marks-api-openapi.yml
- filename: caplight-com-funding-rounds-api-openapi.yml
  format: yaml
  label: Caplight Funding Rounds API
  slug: caplight-com-funding-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-funding-rounds-api-openapi.yml
- filename: caplight-com-investors-api-openapi.yml
  format: yaml
  label: Caplight Investors API
  slug: caplight-com-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-investors-api-openapi.yml
- filename: caplight-com-live-orderbook-api-openapi.yml
  format: yaml
  label: Caplight Live Orderbook API
  slug: caplight-com-live-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-live-orderbook-api-openapi.yml
- filename: caplight-com-news-api-openapi.yml
  format: yaml
  label: Caplight News API
  slug: caplight-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-news-api-openapi.yml
- filename: caplight-com-order-history-api-openapi.yml
  format: yaml
  label: Caplight Order History API
  slug: caplight-com-order-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-order-history-api-openapi.yml
- filename: caplight-com-order-update-events-api-openapi.yml
  format: yaml
  label: Caplight Order Update Events API
  slug: caplight-com-order-update-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-order-update-events-api-openapi.yml
- filename: caplight-com-stock-splits-api-openapi.yml
  format: yaml
  label: Caplight Stock Splits API
  slug: caplight-com-stock-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-stock-splits-api-openapi.yml
- filename: caplight-com-trade-history-api-openapi.yml
  format: yaml
  label: Caplight Trade History API
  slug: caplight-com-trade-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-trade-history-api-openapi.yml
- filename: caplight-com-market-price-api-openapi.yml
  format: yaml
  label: Caplight Market Price API
  slug: caplight-com-market-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caplight-com/openapi/caplight-com-market-price-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Caplight Authentication
name_suffix: Authentication
oauth_flows: []
overview: Caplight secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Caplight
provider_slug: caplight-com
scheme_count: 2
schemes:
- description: Caplight API authentication is managed through an api_key header value. Please contact us if you do not yet have an API key.
  in: header
  name: api_key
  parameter: api_key
  provisioning: Keys are issued on request (contact@caplight.com); the REST API is a paid add-on to Caplight Data.
  sources:
  - openapi/caplight-com-openapi.yml
  type: apiKey
- description: '"Do I need an API key? No, you just need an account on Caplight." The MCP server is added as a custom connector in Claude.ai / Claude Desktop and authorizes with the user''s Caplight account.'
  docs: https://www.caplight.com/products/mcp
  name: caplight-account (MCP)
  surface: https://platform.caplight.com/mcp
  type: account-login
slug: caplight-com-authentication
source_filename: caplight-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource: https://us-central1-caplight-prod.cloudfunctions.net/api/v2/spec\ndocs: https://platform.caplight.com/api/documentation.html\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: api_key\n  description: Caplight API authentication is managed through an api_key header value. Please\n    contact us if you do not yet have an API key.\n  provisioning: Keys are issued on request (contact@caplight.com); the REST API is a paid add-on to Caplight Data.\n  sources:\n  - openapi/caplight-com-openapi.yml\n- name: caplight-account (MCP)\n  type: account-login\n  surface: https://platform.caplight.com/mcp\n  description: >-\n    \"Do I need an API key? No, you just need an account on Caplight.\" The MCP server is added as a custom connector in Claude.ai / Claude Desktop and authorizes with the user's Caplight account.\n  docs: https://www.caplight.com/products/mcp\n\
  notes:\n- The marketing page https://www.caplight.com/products/api shows a sample using \"Authorization Bearer\" against api.caplight.com; the published contract and reference document only the api_key header on the cloudfunctions host. The contract is treated as authoritative.\n"
source_yaml_url: https://artifacts.apis.io/caplight-com/authentication/caplight-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Private Markets
- Secondary Markets
- Market Data
- Financial Data
- Venture Capital
- Trading
- MCP
---
