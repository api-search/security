---
anonymous_access: false
api_key_in: []
api_specs:
- filename: portravo-com-metros-api-openapi.yml
  format: yaml
  label: Portravo Metros API
  slug: portravo-com-metros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portravo-com/openapi/portravo-com-metros-api-openapi.yml
- filename: portravo-com-projects-api-openapi.yml
  format: yaml
  label: Portravo Projects API
  slug: portravo-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portravo-com/openapi/portravo-com-projects-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Portravo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Portravo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Portravo
provider_slug: portravo-com
scheme_count: 1
schemes:
- bearerFormat: ptrv_up_ upload token
  description: The clientToken from one upload grant. Valid only for that grant's uploadUrl until expiresAt.
  name: UploadToken
  scheme: bearer
  sources:
  - openapi/portravo-com-openapi.json
  type: http
slug: portravo-com-authentication
source_filename: portravo-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/portravo-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: UploadToken\n  type: http\n  scheme: bearer\n  bearerFormat: ptrv_up_ upload token\n  description: The clientToken from one upload grant. Valid only for that grant's uploadUrl\n    until expiresAt.\n  sources:\n  - openapi/portravo-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/portravo-com/authentication/portravo-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Construction
- Estimating
- Software-as-a-Service
- Contractors
---
