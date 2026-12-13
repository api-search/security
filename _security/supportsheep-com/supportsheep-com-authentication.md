---
anonymous_access: false
api_key_in: []
api_specs:
- filename: supportsheep-com-mcp-api-openapi.yml
  format: yaml
  label: Supportsheep MCP API
  slug: supportsheep-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supportsheep-com/openapi/supportsheep-com-mcp-api-openapi.yml
- filename: supportsheep-com-signup-api-openapi.yml
  format: yaml
  label: Supportsheep Signup API
  slug: supportsheep-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supportsheep-com/openapi/supportsheep-com-signup-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Supportsheep Authentication
name_suffix: Authentication
oauth_flows: []
overview: Supportsheep secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Supportsheep
provider_slug: supportsheep-com
scheme_count: 1
schemes:
- bearerFormat: API key
  description: Obtain a key from https://supportsheep.com/api/v1/agent/signup. It is shown once.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/supportsheep-com-openapi.json
  type: http
slug: supportsheep-com-authentication
source_filename: supportsheep-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/supportsheep-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: Obtain a key from https://supportsheep.com/api/v1/agent/signup. It is shown once.\n  sources:\n  - openapi/supportsheep-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/supportsheep-com/authentication/supportsheep-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Customer Service
- Voice
- Chatbots
- Knowledge Base
---
