---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pipeshift-audio-api-openapi.yml
  format: yaml
  label: Pipeshift Audio API
  slug: pipeshift-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-audio-api-openapi.yml
- filename: pipeshift-chat-api-openapi.yml
  format: yaml
  label: Pipeshift Chat API
  slug: pipeshift-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-chat-api-openapi.yml
- filename: pipeshift-embedding-generation-api-openapi.yml
  format: yaml
  label: Pipeshift Embedding Generation API
  slug: pipeshift-embedding-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-embedding-generation-api-openapi.yml
- filename: pipeshift-fastapi-api-openapi.yml
  format: yaml
  label: Pipeshift Fast API
  slug: pipeshift-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-fastapi-api-openapi.yml
- filename: pipeshift-pipeshift-inference-api-api-openapi.yml
  format: yaml
  label: Pipeshift Pipeshift Inference API
  slug: pipeshift-pipeshift-inference-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-pipeshift-inference-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pipeshift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pipeshift secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pipeshift
provider_slug: pipeshift
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/pipeshift-openapi.yml
  type: http
slug: pipeshift-authentication
source_filename: pipeshift-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/pipeshift-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/pipeshift-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pipeshift/authentication/pipeshift-authentication.yml
summary_line: http · 1 scheme
tags:
- Inference
- Artificial Intelligence
- LLM
- Machine Learning
- Model Deployment
- Speech-to-Text
- Embeddings
- Company
---
