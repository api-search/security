---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fermyontechnologies-openapi.json
  format: json
  label: Fermyon Cloud API
  slug: fermyon-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyontechnologies/openapi/fermyontechnologies-openapi.json
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Fermyon Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fermyon Technologies secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Fermyon Technologies
provider_slug: fermyontechnologies
scheme_count: 1
schemes:
- description: 'JWT Authorization header using the Bearer scheme. Example: "Authorization: Bearer {token}"'
  in: header
  name: Bearer
  parameter: Authorization
  sources:
  - openapi/fermyontechnologies-openapi.json
  type: apiKey
slug: fermyontechnologies-authentication
source_filename: fermyontechnologies-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/fermyontechnologies-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'JWT Authorization header using the Bearer scheme. Example: \"Authorization: Bearer\n    {token}\"'\n  sources:\n  - openapi/fermyontechnologies-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/fermyontechnologies/authentication/fermyontechnologies-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
---
