---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: weftly-ai-jobs-api-openapi.yml
  format: yaml
  label: Woven Record Media, Inc. Jobs API
  slug: weftly-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weftly-ai/openapi/weftly-ai-jobs-api-openapi.yml
- filename: weftly-ai-sessions-api-openapi.yml
  format: yaml
  label: Woven Record Media, Inc. Sessions API
  slug: weftly-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weftly-ai/openapi/weftly-ai-sessions-api-openapi.yml
- filename: weftly-ai-test-api-openapi.yml
  format: yaml
  label: Woven Record Media, Inc. Test API
  slug: weftly-ai-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weftly-ai/openapi/weftly-ai-test-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Woven Record Media, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Woven Record Media, Inc. secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Woven Record Media, Inc.
provider_slug: weftly-ai
scheme_count: 1
schemes:
- description: 'Anonymous session token from POST /api/v1/sessions, sent as `Authorization: Bearer <token>`.'
  in: header
  name: apiKey
  parameter: Authorization
  sources:
  - openapi/weftly-ai-openapi.yml
  type: apiKey
slug: weftly-ai-authentication
source_filename: weftly-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/weftly-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Anonymous session token from POST /api/v1/sessions, sent as `Authorization:\n    Bearer <token>`.'\n  sources:\n  - openapi/weftly-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/weftly-ai/authentication/weftly-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Video
- Transcription
- Artificial Intelligence
- Content Creation
- MCP
---
