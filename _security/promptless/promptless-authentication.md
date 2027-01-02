---
anonymous_access: false
api_key_in: []
api_specs:
- filename: promptless-agent-sign-up-api-openapi.yml
  format: yaml
  label: Promptless Agent sign-up API
  slug: promptless-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-agent-sign-up-api-openapi.yml
- filename: promptless-read-endpoints-api-openapi.yml
  format: yaml
  label: Promptless Read endpoints API
  slug: promptless-read-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-read-endpoints-api-openapi.yml
- filename: promptless-term-base-api-openapi.yml
  format: yaml
  label: Promptless Term base API
  slug: promptless-term-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-term-base-api-openapi.yml
- filename: promptless-triggers-api-openapi.yml
  format: yaml
  label: Promptless Triggers API
  slug: promptless-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-triggers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Promptless Authentication
name_suffix: Authentication
oauth_flows: []
overview: Promptless secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Promptless
provider_slug: promptless
scheme_count: 1
schemes:
- description: Organization API key issued from Settings > API Access.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/promptless-openapi.yml
  type: http
slug: promptless-authentication
source_filename: promptless-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/promptless-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Organization API key issued from Settings > API Access.\n  sources:\n  - openapi/promptless-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/promptless/authentication/promptless-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Documentation
- AI Agents
- Developer Tools
- MCP
- Technical Writing
- Automation
---
