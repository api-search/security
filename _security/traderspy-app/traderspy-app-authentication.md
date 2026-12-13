---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: traderspy-app-ai-signals-api-openapi.yml
  format: yaml
  label: TraderSpy AI signals API
  slug: traderspy-app-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-ai-signals-api-openapi.yml
- filename: traderspy-app-analysis-api-openapi.yml
  format: yaml
  label: TraderSpy Analysis API
  slug: traderspy-app-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-analysis-api-openapi.yml
- filename: traderspy-app-market-data-api-openapi.yml
  format: yaml
  label: TraderSpy Market data API
  slug: traderspy-app-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-market-data-api-openapi.yml
- filename: traderspy-app-smart-money-api-openapi.yml
  format: yaml
  label: TraderSpy Smart money API
  slug: traderspy-app-smart-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-smart-money-api-openapi.yml
- filename: traderspy-app-your-strategies-api-openapi.yml
  format: yaml
  label: TraderSpy Your strategies API
  slug: traderspy-app-your-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-your-strategies-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: TraderSpy Authentication
name_suffix: Authentication
oauth_flows: []
overview: TraderSpy secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TraderSpy
provider_slug: traderspy-app
scheme_count: 2
schemes:
- description: '`Authorization: Bearer tspy_…`. Never in the URL.'
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/traderspy-app-openapi.json
  type: http
- description: The same key in its own header.
  in: header
  name: headerKey
  parameter: X-API-Key
  sources:
  - openapi/traderspy-app-openapi.json
  type: apiKey
slug: traderspy-app-authentication
source_filename: traderspy-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/traderspy-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer tspy_…`. Never in the URL.'\n  sources:\n  - openapi/traderspy-app-openapi.json\n- name: headerKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: The same key in its own header.\n  sources:\n  - openapi/traderspy-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/traderspy-app/authentication/traderspy-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Cryptocurrency
- Analytics
- Market Data
---
