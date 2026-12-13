---
anonymous_access: false
api_key_in: []
api_specs:
- filename: popnow-ai-account-api-openapi.yml
  format: yaml
  label: PopNow AI Account API
  slug: popnow-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popnow-ai/openapi/popnow-ai-account-api-openapi.yml
- filename: popnow-ai-agent-skills-api-openapi.yml
  format: yaml
  label: PopNow AI Agent Skills API
  slug: popnow-ai-agent-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popnow-ai/openapi/popnow-ai-agent-skills-api-openapi.yml
- filename: popnow-ai-assets-api-openapi.yml
  format: yaml
  label: PopNow AI Assets API
  slug: popnow-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popnow-ai/openapi/popnow-ai-assets-api-openapi.yml
- filename: popnow-ai-media-api-openapi.yml
  format: yaml
  label: PopNow AI Media API
  slug: popnow-ai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popnow-ai/openapi/popnow-ai-media-api-openapi.yml
- filename: popnow-ai-models-api-openapi.yml
  format: yaml
  label: PopNow AI Models API
  slug: popnow-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popnow-ai/openapi/popnow-ai-models-api-openapi.yml
- filename: popnow-ai-openai-compatible-api-openapi.yml
  format: yaml
  label: PopNow AI OpenAI Compatible API
  slug: popnow-ai-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popnow-ai/openapi/popnow-ai-openai-compatible-api-openapi.yml
- filename: popnow-ai-recipes-api-openapi.yml
  format: yaml
  label: PopNow AI Recipes API
  slug: popnow-ai-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popnow-ai/openapi/popnow-ai-recipes-api-openapi.yml
- filename: popnow-ai-tasks-api-openapi.yml
  format: yaml
  label: PopNow AI Tasks API
  slug: popnow-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popnow-ai/openapi/popnow-ai-tasks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PopNow AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: PopNow AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PopNow AI
provider_slug: popnow-ai
scheme_count: 1
schemes:
- bearerFormat: sk-popnow-<48 lowercase hex characters>
  description: 'Send `Authorization: Bearer sk-popnow-...`. Create keys in the developer console at https://popnow.ai/api/console and keep them server-side.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/popnow-ai-openapi.yml
  type: http
slug: popnow-ai-authentication
source_filename: popnow-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/popnow-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: sk-popnow-<48 lowercase hex characters>\n  description: 'Send `Authorization: Bearer sk-popnow-...`. Create keys in the developer console\n    at https://popnow.ai/api/console and keep them server-side.'\n  sources:\n  - openapi/popnow-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/popnow-ai/authentication/popnow-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Pay-as-you-go
- Creative Studio
---
