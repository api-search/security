---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sebbi-pro-x-api-openapi.yml
  format: yaml
  label: SEBBI.PRO X API
  slug: sebbi-pro-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sebbi-pro/openapi/sebbi-pro-x-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SEBBI.PRO Authentication
name_suffix: Authentication
oauth_flows: []
overview: SEBBI.PRO secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SEBBI.PRO
provider_slug: sebbi-pro
scheme_count: 1
schemes:
- description: Your sebbi.pro key (al_live_...)
  name: bearer
  scheme: bearer
  sources:
  - openapi/sebbi-pro-openapi.json
  type: http
slug: sebbi-pro-authentication
source_filename: sebbi-pro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sebbi-pro-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Your sebbi.pro key (al_live_...)\n  sources:\n  - openapi/sebbi-pro-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sebbi-pro/authentication/sebbi-pro-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Security
- Compliance
- Blockchain
- Platform
---
