---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kloqk-com-openapi.yml
  format: yaml
  label: Kloqk API
  slug: kloqk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kloqk-com/openapi/kloqk-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Kloqk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kloqk secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Kloqk
provider_slug: kloqk-com
scheme_count: 1
schemes:
- description: 'An API key from Settings > Integrations, sent as `Authorization: Bearer klq_live_...`. Read-only or read and write; pay rates and amounts only for keys the owner marked "Can see pay".'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/kloqk-com-openapi.yml
  type: http
slug: kloqk-com-authentication
source_filename: kloqk-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/kloqk-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'An API key from Settings > Integrations, sent as `Authorization: Bearer klq_live_...`.\n    Read-only or read and write; pay rates and amounts only for keys the owner marked \"Can see\n    pay\".'\n  sources:\n  - openapi/kloqk-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/kloqk-com/authentication/kloqk-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Time Tracking
- Time Clock
- Timesheets
- Scheduling
- Time Off
- Payroll
- Human Resources
- Workforce Management
- MCP
---
