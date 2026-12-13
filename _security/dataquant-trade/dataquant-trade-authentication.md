---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: dataquant-trade-candles-api-openapi.yml
  format: yaml
  label: DataQuant Candles API
  slug: dataquant-trade-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-candles-api-openapi.yml
- filename: dataquant-trade-instruments-api-openapi.yml
  format: yaml
  label: DataQuant Instruments API
  slug: dataquant-trade-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-instruments-api-openapi.yml
- filename: dataquant-trade-macro-api-openapi.yml
  format: yaml
  label: DataQuant Macro API
  slug: dataquant-trade-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-macro-api-openapi.yml
- filename: dataquant-trade-quota-api-openapi.yml
  format: yaml
  label: DataQuant Quota API
  slug: dataquant-trade-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-quota-api-openapi.yml
- filename: dataquant-trade-screening-api-openapi.yml
  format: yaml
  label: DataQuant Screening API
  slug: dataquant-trade-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-screening-api-openapi.yml
- filename: dataquant-trade-snapshots-api-openapi.yml
  format: yaml
  label: DataQuant Snapshots API
  slug: dataquant-trade-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-snapshots-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: DataQuant Authentication
name_suffix: Authentication
oauth_flows: []
overview: DataQuant secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DataQuant
provider_slug: dataquant-trade
scheme_count: 1
schemes:
- description: Issued from your account dashboard. Treat it as confidential and send it only over HTTPS.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/dataquant-trade-openapi.yml
  type: apiKey
slug: dataquant-trade-authentication
source_filename: dataquant-trade-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: derived\nsource: openapi/dataquant-trade-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Issued from your account dashboard. Treat it as confidential and send it only\n    over HTTPS.\n  sources:\n  - openapi/dataquant-trade-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/dataquant-trade/authentication/dataquant-trade-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Financial Data
- Market Data
- Quantitative Research
---
