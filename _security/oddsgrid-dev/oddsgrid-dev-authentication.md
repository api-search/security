---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: oddsgrid-dev-account-api-openapi.yml
  format: yaml
  label: OddsGrid Account API
  slug: oddsgrid-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-account-api-openapi.yml
- filename: oddsgrid-dev-core-api-openapi.yml
  format: yaml
  label: OddsGrid Core API
  slug: oddsgrid-dev-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-core-api-openapi.yml
- filename: oddsgrid-dev-football-database-api-openapi.yml
  format: yaml
  label: OddsGrid Football database API
  slug: oddsgrid-dev-football-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-football-database-api-openapi.yml
- filename: oddsgrid-dev-multi-bookmaker-odds-api-openapi.yml
  format: yaml
  label: OddsGrid Multi-bookmaker odds API
  slug: oddsgrid-dev-multi-bookmaker-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-multi-bookmaker-odds-api-openapi.yml
- filename: oddsgrid-dev-odds-api-openapi.yml
  format: yaml
  label: OddsGrid Odds API
  slug: oddsgrid-dev-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-odds-api-openapi.yml
- filename: oddsgrid-dev-odds-history-api-openapi.yml
  format: yaml
  label: OddsGrid Odds history API
  slug: oddsgrid-dev-odds-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-odds-history-api-openapi.yml
- filename: oddsgrid-dev-public-api-openapi.yml
  format: yaml
  label: OddsGrid Public API
  slug: oddsgrid-dev-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-public-api-openapi.yml
- filename: oddsgrid-dev-statistics-api-openapi.yml
  format: yaml
  label: OddsGrid Statistics API
  slug: oddsgrid-dev-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-statistics-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: OddsGrid Authentication
name_suffix: Authentication
oauth_flows: []
overview: OddsGrid secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OddsGrid
provider_slug: oddsgrid-dev
scheme_count: 2
schemes:
- description: Test keys start with og_test_, paid keys with og_live_.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/oddsgrid-dev-openapi.json
  type: apiKey
- description: 'Same key as X-API-Key, sent as Authorization: Bearer <key>.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/oddsgrid-dev-openapi.json
  type: http
slug: oddsgrid-dev-authentication
source_filename: oddsgrid-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/oddsgrid-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Test keys start with og_test_, paid keys with og_live_.\n  sources:\n  - openapi/oddsgrid-dev-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Same key as X-API-Key, sent as Authorization: Bearer <key>.'\n  sources:\n  - openapi/oddsgrid-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/oddsgrid-dev/authentication/oddsgrid-dev-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Football
- Odds
- Data
---
