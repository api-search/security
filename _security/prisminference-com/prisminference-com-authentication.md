---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: prisminference-com-anthropic-api-openapi.yml
  format: yaml
  label: Prism Anthropic API
  slug: prisminference-com-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-anthropic-api-openapi.yml
- filename: prisminference-com-health-api-openapi.yml
  format: yaml
  label: Prism Health API
  slug: prisminference-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-health-api-openapi.yml
- filename: prisminference-com-models-api-openapi.yml
  format: yaml
  label: Prism Models API
  slug: prisminference-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-models-api-openapi.yml
- filename: prisminference-com-openai-api-openapi.yml
  format: yaml
  label: Prism Open AI API
  slug: prisminference-com-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-openai-api-openapi.yml
- filename: prisminference-com-prism-inference-api-api-openapi.yml
  format: yaml
  label: Prism Prism Inference API
  slug: prisminference-com-prism-inference-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-prism-inference-api-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Prism Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prism secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Prism
provider_slug: prisminference-com
scheme_count: 2
schemes:
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/prisminference-com-openapi.yml
  type: http
- in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/prisminference-com-openapi.yml
  type: apiKey
slug: prisminference-com-authentication
source_filename: prisminference-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/prisminference-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/prisminference-com-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/prisminference-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/prisminference-com/authentication/prisminference-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Open-Weight Models
- OpenAI-Compatible
- Anthropic Compatible
- Coding Agents
- Zero Data Retention
---
