---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ribbiot-changelog-api-openapi.yml
  format: yaml
  label: Ribbiot Changelog API
  slug: ribbiot-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-changelog-api-openapi.yml
- filename: ribbiot-customers-api-openapi.yml
  format: yaml
  label: Ribbiot Customers API
  slug: ribbiot-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-customers-api-openapi.yml
- filename: ribbiot-health-api-openapi.yml
  format: yaml
  label: Ribbiot Health API
  slug: ribbiot-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-health-api-openapi.yml
- filename: ribbiot-jobs-api-openapi.yml
  format: yaml
  label: Ribbiot Jobs API
  slug: ribbiot-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-jobs-api-openapi.yml
- filename: ribbiot-openapi-json-api-openapi.yml
  format: yaml
  label: Ribbiot Openapi.json API
  slug: ribbiot-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-openapi-json-api-openapi.yml
- filename: ribbiot-roles-api-openapi.yml
  format: yaml
  label: Ribbiot Roles API
  slug: ribbiot-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-roles-api-openapi.yml
- filename: ribbiot-status-api-openapi.yml
  format: yaml
  label: Ribbiot Status API
  slug: ribbiot-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-status-api-openapi.yml
- filename: ribbiot-users-api-openapi.yml
  format: yaml
  label: Ribbiot Users API
  slug: ribbiot-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-users-api-openapi.yml
- filename: ribbiot-vendors-api-openapi.yml
  format: yaml
  label: Ribbiot Vendors API
  slug: ribbiot-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribbiot/openapi/ribbiot-vendors-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Ribbiot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ribbiot secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ribbiot
provider_slug: ribbiot
scheme_count: 1
schemes:
- description: 'API key issued by Ribbiot: `rbbt_live_…` in production, `rbbt_test_…` in sandbox and development.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ribbiot-openapi.json
  type: http
slug: ribbiot-authentication
source_filename: ribbiot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: derived\nsource: openapi/ribbiot-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key issued by Ribbiot: `rbbt_live_…` in production, `rbbt_test_…` in sandbox\n    and development.'\n  sources:\n  - openapi/ribbiot-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ribbiot/authentication/ribbiot-authentication.yml
summary_line: http · 1 scheme
tags:
- Specialty Trades
- Equipment Management
- Job Scheduling
- Field Operations
- Mobile App
- AI Platform
---
