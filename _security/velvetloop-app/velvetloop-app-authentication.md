---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: velvetloop-app-openapi.yml
  format: yaml
  label: VelvetLoop Public API
  slug: velvetloop-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velvetloop-app/openapi/velvetloop-app-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: VelvetLoop Authentication
name_suffix: Authentication
oauth_flows: []
overview: VelvetLoop secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: VelvetLoop
provider_slug: velvetloop-app
scheme_count: 2
schemes:
- bearerFormat: vl_live_*
  description: 'VelvetLoop workspace API key passed as Authorization: Bearer vl_live_...'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/velvetloop-app-openapi.yml
  type: http
- description: VelvetLoop workspace API key passed in x-api-key header.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/velvetloop-app-openapi.yml
  type: apiKey
slug: velvetloop-app-authentication
source_filename: velvetloop-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/velvetloop-app-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: vl_live_*\n  description: 'VelvetLoop workspace API key passed as Authorization: Bearer vl_live_...'\n  sources:\n  - openapi/velvetloop-app-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: VelvetLoop workspace API key passed in x-api-key header.\n  sources:\n  - openapi/velvetloop-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/velvetloop-app/authentication/velvetloop-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Generative AI
- Image Generation
- Video Generation
- Creator Economy
- MCP
- Content Creation
---
