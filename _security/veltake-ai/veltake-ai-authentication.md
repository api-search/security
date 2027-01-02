---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: veltake-ai-account-api-openapi.yml
  format: yaml
  label: Veltake AI Account API
  slug: veltake-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-account-api-openapi.yml
- filename: veltake-ai-chat-api-openapi.yml
  format: yaml
  label: Veltake AI Chat API
  slug: veltake-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-chat-api-openapi.yml
- filename: veltake-ai-models-api-openapi.yml
  format: yaml
  label: Veltake AI Models API
  slug: veltake-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-models-api-openapi.yml
- filename: veltake-ai-predictions-api-openapi.yml
  format: yaml
  label: Veltake AI Predictions API
  slug: veltake-ai-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-predictions-api-openapi.yml
- filename: veltake-ai-uploads-api-openapi.yml
  format: yaml
  label: Veltake AI Uploads API
  slug: veltake-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-uploads-api-openapi.yml
- filename: veltake-ai-webhooks-api-openapi.yml
  format: yaml
  label: Veltake AI Webhooks API
  slug: veltake-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Veltake AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veltake AI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Veltake AI
provider_slug: veltake-ai
scheme_count: 2
schemes:
- bearerFormat: vtk_live_
  description: 'A Veltake API key (vtk_live_…) as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/veltake-ai-openapi.yml
  type: http
- description: 'The same API key as `x-api-key: <key>`.'
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/veltake-ai-openapi.yml
  type: apiKey
slug: veltake-ai-authentication
source_filename: veltake-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/veltake-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: vtk_live_\n  description: 'A Veltake API key (vtk_live_…) as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/veltake-ai-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'The same API key as `x-api-key: <key>`.'\n  sources:\n  - openapi/veltake-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/veltake-ai/authentication/veltake-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video Generation
- Image Generation
- MCP
- Media
---
