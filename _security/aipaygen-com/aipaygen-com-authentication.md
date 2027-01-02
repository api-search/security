---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aipaygen-com-openapi.yml
  format: yaml
  label: AIPayGen API
  slug: aipaygen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aipaygen-com/openapi/aipaygen-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AIPayGen Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIPayGen secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AIPayGen
provider_slug: aipaygen-com
scheme_count: 1
schemes:
- bearerFormat: apg_...
  name: apiKey
  scheme: bearer
  sources:
  - openapi/aipaygen-com-openapi.yml
  type: http
slug: aipaygen-com-authentication
source_filename: aipaygen-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/aipaygen-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: apg_...\n  sources:\n  - openapi/aipaygen-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aipaygen-com/authentication/aipaygen-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI Agents
- MCP
- Pay-per-call
- x402
- Web Intelligence
- Marketplace
---
