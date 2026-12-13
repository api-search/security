---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pho-chat-agents-api-openapi.yml
  format: yaml
  label: Phở Chat Agents API
  slug: pho-chat-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pho-chat/openapi/pho-chat-agents-api-openapi.yml
- filename: pho-chat-artifacts-api-openapi.yml
  format: yaml
  label: Phở Chat Artifacts API
  slug: pho-chat-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pho-chat/openapi/pho-chat-artifacts-api-openapi.yml
- filename: pho-chat-runs-api-openapi.yml
  format: yaml
  label: Phở Chat Runs API
  slug: pho-chat-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pho-chat/openapi/pho-chat-runs-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Phở Chat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phở Chat secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Phở Chat
provider_slug: pho-chat
scheme_count: 1
schemes:
- bearerFormat: pho_sk_…
  name: bearer
  scheme: bearer
  sources:
  - openapi/pho-chat-openapi.json
  type: http
slug: pho-chat-authentication
source_filename: pho-chat-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/pho-chat-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: pho_sk_…\n  sources:\n  - openapi/pho-chat-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pho-chat/authentication/pho-chat-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Healthcare
- Research
- Citations
- Clinical
---
