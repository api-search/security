---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: parcl1b4a-for-sale-market-metrics-api-openapi.yml
  format: yaml
  label: Parcl Labs For Sale Market Metrics API
  slug: parcl1b4a-for-sale-market-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-for-sale-market-metrics-api-openapi.yml
- filename: parcl1b4a-investor-metrics-api-openapi.yml
  format: yaml
  label: Parcl Labs Investor Metrics API
  slug: parcl1b4a-investor-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-investor-metrics-api-openapi.yml
- filename: parcl1b4a-market-metrics-api-openapi.yml
  format: yaml
  label: Parcl Labs Market Metrics API
  slug: parcl1b4a-market-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-market-metrics-api-openapi.yml
- filename: parcl1b4a-new-construction-metrics-api-openapi.yml
  format: yaml
  label: Parcl Labs New Construction Metrics API
  slug: parcl1b4a-new-construction-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-new-construction-metrics-api-openapi.yml
- filename: parcl1b4a-portfolio-metrics-api-openapi.yml
  format: yaml
  label: Parcl Labs Portfolio Metrics API
  slug: parcl1b4a-portfolio-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-portfolio-metrics-api-openapi.yml
- filename: parcl1b4a-price-feed-api-openapi.yml
  format: yaml
  label: Parcl Labs Price Feed API
  slug: parcl1b4a-price-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-price-feed-api-openapi.yml
- filename: parcl1b4a-property-api-openapi.yml
  format: yaml
  label: Parcl Labs Property API
  slug: parcl1b4a-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-property-api-openapi.yml
- filename: parcl1b4a-rental-market-metrics-api-openapi.yml
  format: yaml
  label: Parcl Labs Rental Market Metrics API
  slug: parcl1b4a-rental-market-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-rental-market-metrics-api-openapi.yml
- filename: parcl1b4a-search-api-openapi.yml
  format: yaml
  label: Parcl Labs Search API
  slug: parcl1b4a-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcl1b4a/openapi/parcl1b4a-search-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Parcl Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parcl Labs secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Parcl Labs
provider_slug: parcl1b4a
scheme_count: 1
schemes:
- in: header
  name: APIKeyHeader
  parameter: Authorization
  sources:
  - openapi/parcl1b4a-openapi.json
  type: apiKey
slug: parcl1b4a-authentication
source_filename: parcl1b4a-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/parcl1b4a-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/parcl1b4a-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/parcl1b4a/authentication/parcl1b4a-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Real Estate
- Data Analytics
- Housing Market
- US Market
---
