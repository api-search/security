---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dealboard-openapi.yml
  format: yaml
  label: Dealboard API
  slug: dealboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealboard/openapi/dealboard-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Dealboard Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dealboard secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Dealboard
provider_slug: dealboard
scheme_count: 1
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/dealboard-boards-api-openapi.yml
  - openapi/dealboard-dealboard-api-api-openapi.yml
  - openapi/dealboard-deals-api-openapi.yml
  - openapi/dealboard-openapi.json
  - openapi/dealboard-reports-api-openapi.yml
  - openapi/dealboard-templates-api-openapi.yml
  type: http
slug: dealboard-authentication
source_filename: dealboard-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: derived\nsource: openapi/dealboard-boards-api-openapi.yml, openapi/dealboard-dealboard-api-api-openapi.yml,\n  openapi/dealboard-deals-api-openapi.yml, openapi/dealboard-openapi.json, openapi/dealboard-reports-api-openapi.yml,\n  openapi/dealboard-templates-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/dealboard-boards-api-openapi.yml\n  - openapi/dealboard-dealboard-api-api-openapi.yml\n  - openapi/dealboard-deals-api-openapi.yml\n  - openapi/dealboard-openapi.json\n  - openapi/dealboard-reports-api-openapi.yml\n  - openapi/dealboard-templates-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/dealboard/authentication/dealboard-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- Integration
---
