---
anonymous_access: false
api_key_in: []
api_specs:
- filename: solvion-ru-heat-loss-api-openapi.yml
  format: yaml
  label: Solvion Heat Loss API
  slug: solvion-ru-heat-loss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solvion-ru/openapi/solvion-ru-heat-loss-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Solvion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Solvion secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Solvion
provider_slug: solvion-ru
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/solvion-ru-openapi.json
  type: http
slug: solvion-ru-authentication
source_filename: solvion-ru-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/solvion-ru-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/solvion-ru-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/solvion-ru/authentication/solvion-ru-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
