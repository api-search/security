---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: ymove-app-account-api-openapi.yml
  format: yaml
  label: Your Move Account API
  slug: ymove-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-account-api-openapi.yml
- filename: ymove-app-exercises-api-openapi.yml
  format: yaml
  label: Your Move Exercises API
  slug: ymove-app-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-exercises-api-openapi.yml
- filename: ymove-app-form-analysis-api-openapi.yml
  format: yaml
  label: Your Move Form Analysis API
  slug: ymove-app-form-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-form-analysis-api-openapi.yml
- filename: ymove-app-meal-plans-api-openapi.yml
  format: yaml
  label: Your Move Meal Plans API
  slug: ymove-app-meal-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-meal-plans-api-openapi.yml
- filename: ymove-app-nutrition-api-openapi.yml
  format: yaml
  label: Your Move Nutrition API
  slug: ymove-app-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-nutrition-api-openapi.yml
- filename: ymove-app-programs-api-openapi.yml
  format: yaml
  label: Your Move Programs API
  slug: ymove-app-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-programs-api-openapi.yml
- filename: ymove-app-recipes-api-openapi.yml
  format: yaml
  label: Your Move Recipes API
  slug: ymove-app-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-recipes-api-openapi.yml
- filename: ymove-app-workouts-api-openapi.yml
  format: yaml
  label: Your Move Workouts API
  slug: ymove-app-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-workouts-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Your Move Authentication
name_suffix: Authentication
oauth_flows: []
overview: Your Move secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Your Move
provider_slug: ymove-app
scheme_count: 2
schemes:
- in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/ymove-app-openapi.json
  type: apiKey
- in: query
  name: ApiKeyQuery
  parameter: api_key
  sources:
  - openapi/ymove-app-openapi.json
  type: apiKey
slug: ymove-app-authentication
source_filename: ymove-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/ymove-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/ymove-app-openapi.json\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  sources:\n  - openapi/ymove-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ymove-app/authentication/ymove-app-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Fitness
- Video
- Nutrition
- White Label
---
