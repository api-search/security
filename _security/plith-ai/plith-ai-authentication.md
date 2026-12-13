---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: plith-ai-auth-api-openapi.yml
  format: yaml
  label: Plith Auth API
  slug: plith-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-auth-api-openapi.yml
- filename: plith-ai-billing-api-openapi.yml
  format: yaml
  label: Plith Billing API
  slug: plith-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-billing-api-openapi.yml
- filename: plith-ai-infrastructure-api-openapi.yml
  format: yaml
  label: Plith Infrastructure API
  slug: plith-ai-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-infrastructure-api-openapi.yml
- filename: plith-ai-platform-api-openapi.yml
  format: yaml
  label: Plith Platform API
  slug: plith-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-platform-api-openapi.yml
- filename: plith-ai-rigor-api-openapi.yml
  format: yaml
  label: Plith Rigor API
  slug: plith-ai-rigor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-rigor-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Plith Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plith secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Plith
provider_slug: plith-ai
scheme_count: 1
schemes:
- description: 'Optional for MCP read-only tools. Required for tools that write data or cost credits. Get one free: curl -X POST https://plith.ai/api/keys'
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/plith-ai-openapi.json
  type: apiKey
slug: plith-ai-authentication
source_filename: plith-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/plith-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'Optional for MCP read-only tools. Required for tools that write data or cost\n    credits. Get one free: curl -X POST https://plith.ai/api/keys'\n  sources:\n  - openapi/plith-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/plith-ai/authentication/plith-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Competitive Analysis
- Code Review
- AI workflow
- Strategy consulting
- Developer Tools
---
