---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bladecp-com-openapi.yml
  format: yaml
  label: BladeCP Customer API
  slug: bladecp-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bladecp-com/openapi/bladecp-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: BladeCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: BladeCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: BladeCP
provider_slug: bladecp-com
scheme_count: 1
schemes:
- description: 'Customer API key (`bcp_*`), sent as `Authorization: Bearer <key>`. Browser session cookies are rejected.'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/bladecp-com-openapi.yml
  type: http
slug: bladecp-com-authentication
source_filename: bladecp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/bladecp-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  description: 'Customer API key (`bcp_*`), sent as `Authorization: Bearer <key>`. Browser session\n    cookies are rejected.'\n  sources:\n  - openapi/bladecp-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/bladecp-com/authentication/bladecp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Web Hosting
- cPanel
- GPU
- AI Models
- OpenAI-Compatible
- WordPress
- Migrations
- WHMCS
- MCP
---
