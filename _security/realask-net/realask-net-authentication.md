---
anonymous_access: false
api_key_in: []
api_specs:
- filename: realask-net-jobs-api-openapi.yml
  format: yaml
  label: Realask Jobs API
  slug: realask-net-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realask-net/openapi/realask-net-jobs-api-openapi.yml
- filename: realask-net-quotes-api-openapi.yml
  format: yaml
  label: Realask Quotes API
  slug: realask-net-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realask-net/openapi/realask-net-quotes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Realask Authentication
name_suffix: Authentication
oauth_flows: []
overview: Realask secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Realask
provider_slug: realask-net
scheme_count: 1
schemes:
- description: job_token returned once when the job was purchased
  name: jobToken
  scheme: bearer
  sources:
  - openapi/realask-net-openapi.json
  type: http
slug: realask-net-authentication
source_filename: realask-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/realask-net-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: jobToken\n  type: http\n  scheme: bearer\n  description: job_token returned once when the job was purchased\n  sources:\n  - openapi/realask-net-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/realask-net/authentication/realask-net-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Verification
- Data
- Privacy
---
