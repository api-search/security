---
anonymous_access: false
api_key_in: []
api_specs:
- filename: svg-new-agent-api-openapi.yml
  format: yaml
  label: SVG.new Agent API
  slug: svg-new-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svg-new/openapi/svg-new-agent-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SVG.new Authentication
name_suffix: Authentication
oauth_flows: []
overview: SVG.new secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SVG.new
provider_slug: svg-new
scheme_count: 1
schemes:
- description: API key starting with svk_. Generate at https://svg.new/account
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/svg-new-openapi.json
  type: http
slug: svg-new-authentication
source_filename: svg-new-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/svg-new-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key starting with svk_. Generate at https://svg.new/account\n  sources:\n  - openapi/svg-new-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/svg-new/authentication/svg-new-authentication.yml
summary_line: http · 1 scheme
tags:
- Image Processing
- Artificial Intelligence
- Vector Graphics
- Software-as-a-Service
---
