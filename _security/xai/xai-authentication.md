---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xai-api-key-api-openapi.yml
  format: yaml
  label: xAI Api Key API
  slug: xai-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-api-key-api-openapi.yml
- filename: xai-chat-api-openapi.yml
  format: yaml
  label: xAI Chat API
  slug: xai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-chat-api-openapi.yml
- filename: xai-complete-api-openapi.yml
  format: yaml
  label: xAI Complete API
  slug: xai-complete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-complete-api-openapi.yml
- filename: xai-completions-api-openapi.yml
  format: yaml
  label: xAI Completions API
  slug: xai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-completions-api-openapi.yml
- filename: xai-documents-api-openapi.yml
  format: yaml
  label: xAI Documents API
  slug: xai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-documents-api-openapi.yml
- filename: xai-embedding-models-api-openapi.yml
  format: yaml
  label: xAI Embedding Models API
  slug: xai-embedding-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-embedding-models-api-openapi.yml
- filename: xai-embeddings-api-openapi.yml
  format: yaml
  label: xAI Embeddings API
  slug: xai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-embeddings-api-openapi.yml
- filename: xai-files-api-openapi.yml
  format: yaml
  label: xAI Files API
  slug: xai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-files-api-openapi.yml
- filename: xai-image-generation-models-api-openapi.yml
  format: yaml
  label: xAI Image Generation Models API
  slug: xai-image-generation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-image-generation-models-api-openapi.yml
- filename: xai-images-api-openapi.yml
  format: yaml
  label: xAI Images API
  slug: xai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-images-api-openapi.yml
- filename: xai-language-models-api-openapi.yml
  format: yaml
  label: xAI Language Models API
  slug: xai-language-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-language-models-api-openapi.yml
- filename: xai-messages-api-openapi.yml
  format: yaml
  label: xAI Messages API
  slug: xai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-messages-api-openapi.yml
- filename: xai-models-api-openapi.yml
  format: yaml
  label: xAI Models API
  slug: xai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-models-api-openapi.yml
- filename: xai-responses-api-openapi.yml
  format: yaml
  label: xAI Responses API
  slug: xai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-responses-api-openapi.yml
- filename: xai-tokenize-text-api-openapi.yml
  format: yaml
  label: xAI Tokenize Text API
  slug: xai-tokenize-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-tokenize-text-api-openapi.yml
- filename: xai-video-generation-models-api-openapi.yml
  format: yaml
  label: xAI Video Generation Models API
  slug: xai-video-generation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-video-generation-models-api-openapi.yml
- filename: xai-videos-api-openapi.yml
  format: yaml
  label: xAI Videos API
  slug: xai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-videos-api-openapi.yml
- filename: xai-me-api-openapi.yml
  format: yaml
  label: xAI Me API
  slug: xai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-me-api-openapi.yml
- filename: xai-skills-api-openapi.yml
  format: yaml
  label: xAI Skills API
  slug: xai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xai/openapi/xai-skills-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: xAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: xAI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: xAI
provider_slug: xai
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/xai-openapi.json
  type: http
slug: xai-authentication
source_filename: xai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/xai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/xai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/xai/authentication/xai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- LLM
- Foundation Models
- Grok
- Generative AI
- Real-Time
- Image Generation
- Video Generation
---
