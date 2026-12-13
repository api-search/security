---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reglayer-ai-agent-api-openapi.yml
  format: yaml
  label: RegLayer Agent API
  slug: reglayer-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reglayer-ai/openapi/reglayer-ai-agent-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RegLayer Authentication
name_suffix: Authentication
oauth_flows: []
overview: RegLayer secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RegLayer
provider_slug: reglayer-ai
scheme_count: 1
schemes:
- description: Use the private RegLayer access token returned with the initial HTTP 402 response.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/reglayer-ai-openapi.json
  type: http
slug: reglayer-ai-authentication
source_filename: reglayer-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/reglayer-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Use the private RegLayer access token returned with the initial HTTP 402 response.\n  sources:\n  - openapi/reglayer-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/reglayer-ai/authentication/reglayer-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Data
- Artificial Intelligence
- Regulatory
- Compliance
- Data Center
---
