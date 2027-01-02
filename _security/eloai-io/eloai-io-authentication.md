---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eloai-io-days-api-openapi.yml
  format: yaml
  label: Elo Days API
  slug: eloai-io-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-days-api-openapi.yml
- filename: eloai-io-me-api-openapi.yml
  format: yaml
  label: Elo Me API
  slug: eloai-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-me-api-openapi.yml
- filename: eloai-io-meals-api-openapi.yml
  format: yaml
  label: Elo Meals API
  slug: eloai-io-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-meals-api-openapi.yml
- filename: eloai-io-sleep-api-openapi.yml
  format: yaml
  label: Elo Sleep API
  slug: eloai-io-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-sleep-api-openapi.yml
- filename: eloai-io-tasks-api-openapi.yml
  format: yaml
  label: Elo Tasks API
  slug: eloai-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-tasks-api-openapi.yml
- filename: eloai-io-workouts-api-openapi.yml
  format: yaml
  label: Elo Workouts API
  slug: eloai-io-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-workouts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Elo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Elo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Elo
provider_slug: eloai-io
scheme_count: 1
schemes:
- description: A key starting elo_, created by the owner in the app
  name: bearer
  scheme: bearer
  sources:
  - openapi/eloai-io-openapi.yml
  type: http
slug: eloai-io-authentication
source_filename: eloai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/eloai-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A key starting elo_, created by the owner in the app\n  sources:\n  - openapi/eloai-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/eloai-io/authentication/eloai-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Personal Productivity
- Health Data
- Wellness
- Mobile App
- Personal Data
- MCP
- A2A
- read-only API
- AI Assistant
---
