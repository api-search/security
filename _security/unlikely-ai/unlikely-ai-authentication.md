---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: unlikely-ai-capabilities-api-openapi.yml
  format: yaml
  label: Unlikely AI Capabilities API
  slug: unlikely-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlikely-ai/openapi/unlikely-ai-capabilities-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Unlikely AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unlikely AI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Unlikely AI
provider_slug: unlikely-ai
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: apikey
  sources:
  - openapi/unlikely-ai-openapi.json
  type: apiKey
slug: unlikely-ai-authentication
source_filename: unlikely-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/unlikely-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: apikey\n  sources:\n  - openapi/unlikely-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/unlikely-ai/authentication/unlikely-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Explainable AI
- Decision Layer
- Enterprise
---
