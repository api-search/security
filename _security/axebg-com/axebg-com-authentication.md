---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: axebg-com-account-api-openapi.yml
  format: yaml
  label: AxeBG Account API
  slug: axebg-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axebg-com/openapi/axebg-com-account-api-openapi.yml
- filename: axebg-com-health-api-openapi.yml
  format: yaml
  label: AxeBG Health API
  slug: axebg-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axebg-com/openapi/axebg-com-health-api-openapi.yml
- filename: axebg-com-mcp-api-openapi.yml
  format: yaml
  label: AxeBG MCP API
  slug: axebg-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axebg-com/openapi/axebg-com-mcp-api-openapi.yml
- filename: axebg-com-removebg-api-openapi.yml
  format: yaml
  label: AxeBG Removebg API
  slug: axebg-com-removebg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axebg-com/openapi/axebg-com-removebg-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: AxeBG Authentication
name_suffix: Authentication
oauth_flows: []
overview: AxeBG secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AxeBG
provider_slug: axebg-com
scheme_count: 2
schemes:
- description: axe_live_… or axe_test_… key
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/axebg-com-openapi.json
  type: apiKey
- description: 'MCP endpoint also accepts Authorization: Bearer <key>'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/axebg-com-openapi.json
  type: http
slug: axebg-com-authentication
source_filename: axebg-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/axebg-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: axe_live_… or axe_test_… key\n  sources:\n  - openapi/axebg-com-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'MCP endpoint also accepts Authorization: Bearer <key>'\n  sources:\n  - openapi/axebg-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/axebg-com/authentication/axebg-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Image Processing
- Background Removal
---
