---
anonymous_access: false
api_key_in: []
api_specs:
- filename: goal-api-com-coaches-api-openapi.yml
  format: yaml
  label: GOAL API Coaches API
  slug: goal-api-com-coaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-coaches-api-openapi.yml
- filename: goal-api-com-countries-api-openapi.yml
  format: yaml
  label: GOAL API Countries API
  slug: goal-api-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-countries-api-openapi.yml
- filename: goal-api-com-fixtures-api-openapi.yml
  format: yaml
  label: GOAL API Fixtures API
  slug: goal-api-com-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-fixtures-api-openapi.yml
- filename: goal-api-com-head-to-head-api-openapi.yml
  format: yaml
  label: GOAL API Head to head API
  slug: goal-api-com-head-to-head-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-head-to-head-api-openapi.yml
- filename: goal-api-com-leagues-api-openapi.yml
  format: yaml
  label: GOAL API Leagues API
  slug: goal-api-com-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-leagues-api-openapi.yml
- filename: goal-api-com-news-api-openapi.yml
  format: yaml
  label: GOAL API News API
  slug: goal-api-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-news-api-openapi.yml
- filename: goal-api-com-odds-api-openapi.yml
  format: yaml
  label: GOAL API Odds API
  slug: goal-api-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-odds-api-openapi.yml
- filename: goal-api-com-players-api-openapi.yml
  format: yaml
  label: GOAL API Players API
  slug: goal-api-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-players-api-openapi.yml
- filename: goal-api-com-predictions-api-openapi.yml
  format: yaml
  label: GOAL API Predictions API
  slug: goal-api-com-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-predictions-api-openapi.yml
- filename: goal-api-com-results-api-openapi.yml
  format: yaml
  label: GOAL API Results API
  slug: goal-api-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-results-api-openapi.yml
- filename: goal-api-com-standings-api-openapi.yml
  format: yaml
  label: GOAL API Standings API
  slug: goal-api-com-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-standings-api-openapi.yml
- filename: goal-api-com-teams-api-openapi.yml
  format: yaml
  label: GOAL API Teams API
  slug: goal-api-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-teams-api-openapi.yml
- filename: goal-api-com-videos-api-openapi.yml
  format: yaml
  label: GOAL API Videos API
  slug: goal-api-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-videos-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: GOAL API Authentication
name_suffix: Authentication
oauth_flows: []
overview: GOAL API secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: GOAL API
provider_slug: goal-api-com
scheme_count: 1
schemes:
- description: 'Your API key, sent as `Authorization: Bearer <YOUR_API_KEY>`. Create one from the dashboard.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/goal-api-com-openapi.json
  type: http
slug: goal-api-com-authentication
source_filename: goal-api-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/goal-api-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your API key, sent as `Authorization: Bearer <YOUR_API_KEY>`. Create one from\n    the dashboard.'\n  sources:\n  - openapi/goal-api-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/goal-api-com/authentication/goal-api-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Sports
- Data
- Football
---
