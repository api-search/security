---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: realty-bingo-alerts-api-openapi.yml
  format: yaml
  label: Realty.Bingo Alerts API
  slug: realty-bingo-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-alerts-api-openapi.yml
- filename: realty-bingo-brief-api-openapi.yml
  format: yaml
  label: Realty.Bingo Brief API
  slug: realty-bingo-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-brief-api-openapi.yml
- filename: realty-bingo-history-api-openapi.yml
  format: yaml
  label: Realty.Bingo History API
  slug: realty-bingo-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-history-api-openapi.yml
- filename: realty-bingo-property-api-openapi.yml
  format: yaml
  label: Realty.Bingo Property API
  slug: realty-bingo-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-property-api-openapi.yml
- filename: realty-bingo-search-api-openapi.yml
  format: yaml
  label: Realty.Bingo Search API
  slug: realty-bingo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-search-api-openapi.yml
- filename: realty-bingo-watchlists-api-openapi.yml
  format: yaml
  label: Realty.Bingo Watchlists API
  slug: realty-bingo-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-watchlists-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Realty.Bingo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Realty.Bingo secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Realty.Bingo
provider_slug: realty-bingo
scheme_count: 2
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/realty-bingo-openapi.yml
  type: http
- in: query
  name: keyQuery
  parameter: key
  sources:
  - openapi/realty-bingo-openapi.yml
  type: apiKey
slug: realty-bingo-authentication
source_filename: realty-bingo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/realty-bingo-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/realty-bingo-openapi.yml\n- name: keyQuery\n  type: apiKey\n  in: query\n  parameter: key\n  sources:\n  - openapi/realty-bingo-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/realty-bingo/authentication/realty-bingo-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Real Estate
- Artificial Intelligence
- Notification
- Home Search
- Property Alerts
---
