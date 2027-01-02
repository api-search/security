---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 1min-ai-openapi-generated.yml
  format: yaml
  label: 1minAI API
  slug: 1min-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1min-ai/openapi/_ae-authored/1min-ai-openapi-generated.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 1minAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1minAI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 1minAI
provider_slug: 1min-ai
scheme_count: 2
schemes:
- applies_to: /api/* endpoints on https://api.1min.ai
  header: API-KEY
  in: header
  name: API-KEY header
  quote: 'For the existing /api/* endpoints: API-KEY: YOUR_API_KEY'
  type: apiKey
- applies_to: /openai/v1/* endpoints
  name: Bearer API key
  quote: 'For the OpenAI-compatible /openai/v1/* endpoints, use Authorization: Bearer YOUR_API_KEY instead.'
  scheme: bearer
  type: http
slug: 1min-ai-authentication
source_filename: 1min-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://docs.1min.ai/docs/api/intro\ndocs: https://docs.1min.ai/docs/api/create-api-key\nschemes:\n- name: API-KEY header\n  type: apiKey\n  in: header\n  header: API-KEY\n  applies_to: /api/* endpoints on https://api.1min.ai\n  quote: 'For the existing /api/* endpoints: API-KEY: YOUR_API_KEY'\n- name: Bearer API key\n  type: http\n  scheme: bearer\n  applies_to: /openai/v1/* endpoints\n  quote: 'For the OpenAI-compatible /openai/v1/* endpoints, use Authorization: Bearer YOUR_API_KEY instead.'\nkey_issuance:\n  self_serve: true\n  steps:\n  - Register for an account on https://app.1min.ai/\n  - Sign in and create an API key.\n  source: https://docs.1min.ai/docs/api/create-api-key\nnotes:\n- 'All API requests require authentication via API key.'\n- 'Keys are team-scoped for billing: credits come from \"the team that owns the API key\" (https://docs.1min.ai/docs/api/specifications/credits-limits).'\n- 'The OpenAI-compatible page\
  \ warns: \"Run these examples on your server; never expose your API key in browser code.\"'\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/1min-ai/authentication/1min-ai-authentication.yml
summary_line: apiKey/http · header API-KEY · 2 schemes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Chat
- Image Generation
- Text to Speech
- Video Generation
- OpenAI Compatible
---
