---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ollama-blobs-api-openapi.yml
  format: yaml
  label: Ollama Blobs API
  slug: ollama-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-blobs-api-openapi.yml
- filename: ollama-chat-completions-api-openapi.yml
  format: yaml
  label: Ollama Chat Completions API
  slug: ollama-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-chat-completions-api-openapi.yml
- filename: ollama-completions-api-openapi.yml
  format: yaml
  label: Ollama Completions API
  slug: ollama-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-completions-api-openapi.yml
- filename: ollama-embeddings-api-openapi.yml
  format: yaml
  label: Ollama Embeddings API
  slug: ollama-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-embeddings-api-openapi.yml
- filename: ollama-generate-api-openapi.yml
  format: yaml
  label: Ollama Generate API
  slug: ollama-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-generate-api-openapi.yml
- filename: ollama-images-api-openapi.yml
  format: yaml
  label: Ollama Images API
  slug: ollama-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-images-api-openapi.yml
- filename: ollama-models-api-openapi.yml
  format: yaml
  label: Ollama Models API
  slug: ollama-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-models-api-openapi.yml
- filename: ollama-responses-api-openapi.yml
  format: yaml
  label: Ollama Responses API
  slug: ollama-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-responses-api-openapi.yml
- filename: ollama-running-models-api-openapi.yml
  format: yaml
  label: Ollama Running Models API
  slug: ollama-running-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-running-models-api-openapi.yml
- filename: ollama-version-api-openapi.yml
  format: yaml
  label: Ollama Version API
  slug: ollama-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-version-api-openapi.yml
- filename: ollama-decision-models-api-openapi.yml
  format: yaml
  label: Ollama Decision Models API
  slug: ollama-decision-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-decision-models-api-openapi.yml
- filename: ollama-balance-api-openapi.yml
  format: yaml
  label: Ollama Balance API
  slug: ollama-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-balance-api-openapi.yml
- filename: ollama-copy-api-openapi.yml
  format: yaml
  label: Ollama Copy API
  slug: ollama-copy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-copy-api-openapi.yml
- filename: ollama-create-api-openapi.yml
  format: yaml
  label: Ollama Create API
  slug: ollama-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-create-api-openapi.yml
- filename: ollama-delete-api-openapi.yml
  format: yaml
  label: Ollama Delete API
  slug: ollama-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-delete-api-openapi.yml
- filename: ollama-embed-api-openapi.yml
  format: yaml
  label: Ollama Embed API
  slug: ollama-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-embed-api-openapi.yml
- filename: ollama-ps-api-openapi.yml
  format: yaml
  label: Ollama Ps API
  slug: ollama-ps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-ps-api-openapi.yml
- filename: ollama-pull-api-openapi.yml
  format: yaml
  label: Ollama Pull API
  slug: ollama-pull-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-pull-api-openapi.yml
- filename: ollama-push-api-openapi.yml
  format: yaml
  label: Ollama Push API
  slug: ollama-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-push-api-openapi.yml
- filename: ollama-show-api-openapi.yml
  format: yaml
  label: Ollama Show API
  slug: ollama-show-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-show-api-openapi.yml
- filename: ollama-systemone-api-openapi.yml
  format: yaml
  label: Ollama Systemone API
  slug: ollama-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-systemone-api-openapi.yml
- filename: ollama-tags-api-openapi.yml
  format: yaml
  label: Ollama Tags API
  slug: ollama-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-tags-api-openapi.yml
- filename: ollama-usage-api-openapi.yml
  format: yaml
  label: Ollama Usage API
  slug: ollama-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollama/openapi/ollama-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Ollama Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ollama secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ollama
provider_slug: ollama
scheme_count: 1
schemes:
- description: API key authentication. The key is accepted but not validated by Ollama. Use any value such as ollama.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ollama-openai-compatibility-api-openapi.yml
  type: http
slug: ollama-authentication
source_filename: ollama-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/ollama-openai-compatibility-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key authentication. The key is accepted but not validated by Ollama. Use\n    any value such as ollama.\n  sources:\n  - openapi/ollama-openai-compatibility-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ollama/authentication/ollama-authentication.yml
summary_line: http · 1 scheme
tags:
- LLM
- Ollama
- Artificial Intelligence
- Models
- AI Models
- Open Models
---
