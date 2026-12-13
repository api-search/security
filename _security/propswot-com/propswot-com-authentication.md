---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: propswot-com-gpt-api-openapi.yml
  format: yaml
  label: PropSWOT Gpt API
  slug: propswot-com-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propswot-com/openapi/propswot-com-gpt-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PropSWOT Authentication
name_suffix: Authentication
oauth_flows: []
overview: PropSWOT secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PropSWOT
provider_slug: propswot-com
scheme_count: 1
schemes:
- description: 'PropSWOT MCP API key. Generate one at pm.propswot.com/dashboard/settings/mcp. Format: ps_live_xxxxxxxx'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/propswot-com-openapi.yaml
  type: apiKey
slug: propswot-com-authentication
source_filename: propswot-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/propswot-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'PropSWOT MCP API key. Generate one at pm.propswot.com/dashboard/settings/mcp.\n    Format: ps_live_xxxxxxxx'\n  sources:\n  - openapi/propswot-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/propswot-com/authentication/propswot-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Property Management
- Artificial Intelligence
- Automation
- Maintenance
- Software-as-a-Service
---
