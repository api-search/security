---
anonymous_access: false
api_key_in: []
api_specs:
- filename: berget-ai-audio-api-openapi.yml
  format: yaml
  label: Berget AI Audio API
  slug: berget-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-audio-api-openapi.yml
- filename: berget-ai-embeddings-api-openapi.yml
  format: yaml
  label: Berget AI Embeddings API
  slug: berget-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-embeddings-api-openapi.yml
- filename: berget-ai-models-api-openapi.yml
  format: yaml
  label: Berget AI Models API
  slug: berget-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-models-api-openapi.yml
- filename: berget-ai-ocr-api-openapi.yml
  format: yaml
  label: Berget AI OCR API
  slug: berget-ai-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-ocr-api-openapi.yml
- filename: berget-ai-rerank-api-openapi.yml
  format: yaml
  label: Berget AI Rerank API
  slug: berget-ai-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-rerank-api-openapi.yml
- filename: berget-ai-system-one-api-openapi.yml
  format: yaml
  label: Berget AI System One API
  slug: berget-ai-system-one-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-system-one-api-openapi.yml
- filename: berget-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Berget AI Chat Completions API
  slug: berget-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Berget AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Berget AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Berget AI
provider_slug: berget-ai
scheme_count: 1
schemes:
- bearerFormat: JWT or API key
  description: 'Bearer token or API key. Pass either a JWT token or an API key (sk_ber_*) in the Authorization header as: Bearer <token>'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/berget-ai-openapi.yml
  type: http
slug: berget-ai-authentication
source_filename: berget-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/berget-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT or API key\n  description: 'Bearer token or API key. Pass either a JWT token or an API key (sk_ber_*) in\n    the Authorization header as: Bearer <token>'\n  sources:\n  - openapi/berget-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/berget-ai/authentication/berget-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Embeddings
- Speech-to-Text
- OCR
- Sweden
- Data Sovereignty
---
