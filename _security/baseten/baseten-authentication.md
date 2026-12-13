---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: baseten-chat-completions-api-openapi.yml
  format: yaml
  label: Baseten Chat Completions API
  slug: baseten-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-chat-completions-api-openapi.yml
- filename: baseten-messages-api-openapi.yml
  format: yaml
  label: Baseten Messages API
  slug: baseten-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-messages-api-openapi.yml
- filename: baseten-async-request-api-openapi.yml
  format: yaml
  label: Baseten Async Request API
  slug: baseten-async-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-async-request-api-openapi.yml
- filename: baseten-non-regional-api-openapi.yml
  format: yaml
  label: Baseten Non Regional API
  slug: baseten-non-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-non-regional-api-openapi.yml
- filename: baseten-regional-api-openapi.yml
  format: yaml
  label: Baseten Regional API
  slug: baseten-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baseten/openapi/baseten-regional-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Baseten Authentication
name_suffix: Authentication
oauth_flows: []
overview: Baseten secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Baseten
provider_slug: baseten
scheme_count: 1
schemes:
- description: 'Use `Api-Key` as the scheme in the Authorization header: `Authorization: Api-Key YOUR_API_KEY`.'
  in: header
  name: ApiKeyAuth
  parameter: Authorization
  sources:
  - openapi/baseten-llm-openapi.json
  - openapi/baseten-messages-openapi.json
  type: apiKey
slug: baseten-authentication
source_filename: baseten-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/baseten-llm-openapi.json, openapi/baseten-messages-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Use `Api-Key` as the scheme in the Authorization header: `Authorization: Api-Key\n    YOUR_API_KEY`.'\n  sources:\n  - openapi/baseten-llm-openapi.json\n  - openapi/baseten-messages-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/baseten/authentication/baseten-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Machine Learning
- Inference
- Deployment
- MLOps
- OpenAI-Compatible
- Anthropic Compatible
- Truss
---
