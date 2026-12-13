---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: permtracker-app-account-api-openapi.yml
  format: yaml
  label: PERM Tracker Account API
  slug: permtracker-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-account-api-openapi.yml
- filename: permtracker-app-cases-api-openapi.yml
  format: yaml
  label: PERM Tracker Cases API
  slug: permtracker-app-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-cases-api-openapi.yml
- filename: permtracker-app-employers-law-firms-and-occupations-api-openapi.yml
  format: yaml
  label: PERM Tracker Employers, law firms and occupations API
  slug: permtracker-app-employers-law-firms-and-occupations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-employers-law-firms-and-occupations-api-openapi.yml
- filename: permtracker-app-exports-api-openapi.yml
  format: yaml
  label: PERM Tracker Exports API
  slug: permtracker-app-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-exports-api-openapi.yml
- filename: permtracker-app-lookups-api-openapi.yml
  format: yaml
  label: PERM Tracker Lookups API
  slug: permtracker-app-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-lookups-api-openapi.yml
- filename: permtracker-app-timing-api-openapi.yml
  format: yaml
  label: PERM Tracker Timing API
  slug: permtracker-app-timing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-timing-api-openapi.yml
- filename: permtracker-app-visa-bulletin-api-openapi.yml
  format: yaml
  label: PERM Tracker Visa bulletin API
  slug: permtracker-app-visa-bulletin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-visa-bulletin-api-openapi.yml
- filename: permtracker-app-webhooks-api-openapi.yml
  format: yaml
  label: PERM Tracker Webhooks API
  slug: permtracker-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: PERM Tracker Authentication
name_suffix: Authentication
oauth_flows: []
overview: PERM Tracker secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PERM Tracker
provider_slug: permtracker-app
scheme_count: 2
schemes:
- description: 'Your key, pt_live_... (or pt_test_... for the sandbox), from Settings > API keys, as Authorization: Bearer <key>.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/permtracker-app-openapi.json
  type: http
- description: The same key in an X-API-Key header, for clients that can't set Authorization.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/permtracker-app-openapi.json
  type: apiKey
slug: permtracker-app-authentication
source_filename: permtracker-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/permtracker-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Your key, pt_live_... (or pt_test_... for the sandbox), from Settings > API\n    keys, as Authorization: Bearer <key>.'\n  sources:\n  - openapi/permtracker-app-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: The same key in an X-API-Key header, for clients that can't set Authorization.\n  sources:\n  - openapi/permtracker-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/permtracker-app/authentication/permtracker-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Immigration
- Tools
- Free
- Data
---
