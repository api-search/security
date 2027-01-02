---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: voracompute-com-chat-completions-api-openapi.yml
  format: yaml
  label: Vora Compute Chat Completions API
  slug: voracompute-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-chat-completions-api-openapi.yml
- filename: voracompute-com-messages-api-openapi.yml
  format: yaml
  label: Vora Compute Messages API
  slug: voracompute-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-messages-api-openapi.yml
- filename: voracompute-com-models-api-openapi.yml
  format: yaml
  label: Vora Compute Models API
  slug: voracompute-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-models-api-openapi.yml
- filename: voracompute-com-responses-api-openapi.yml
  format: yaml
  label: Vora Compute Responses API
  slug: voracompute-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-responses-api-openapi.yml
- filename: voracompute-com-usage-api-openapi.yml
  format: yaml
  label: Vora Compute Usage API
  slug: voracompute-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-usage-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Vora Compute Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vora Compute secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vora Compute
provider_slug: voracompute-com
scheme_count: 2
schemes:
- bearerFormat: vora_sk_...
  description: Vora Compute API key (environment variable `VORA_API_KEY`, prefix `vora_sk_`). Create keys at https://inference.voracompute.com/console/keys or run `vora login`.
  name: VORA_API_KEY
  scheme: bearer
  sources:
  - openapi/voracompute-com-openapi.yml
  type: http
- description: Anthropic-compatible API key header accepted by POST /v1/messages and POST /v1/messages/count_tokens.
  in: header
  name: AnthropicApiKey
  parameter: x-api-key
  sources:
  - openapi/voracompute-com-openapi.yml
  type: apiKey
slug: voracompute-com-authentication
source_filename: voracompute-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/voracompute-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: VORA_API_KEY\n  type: http\n  scheme: bearer\n  bearerFormat: vora_sk_...\n  description: Vora Compute API key (environment variable `VORA_API_KEY`, prefix `vora_sk_`).\n    Create keys at https://inference.voracompute.com/console/keys or run `vora login`.\n  sources:\n  - openapi/voracompute-com-openapi.yml\n- name: AnthropicApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Anthropic-compatible API key header accepted by POST /v1/messages and POST /v1/messages/count_tokens.\n  sources:\n  - openapi/voracompute-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/voracompute-com/authentication/voracompute-com-authentication.yml
summary_line: apiKey/http · header AnthropicApiKey · 2 schemes
tags:
- Artificial Intelligence
- Inference
- Open-Weight Models
- OpenAI-Compatible
- Anthropic Compatible
- European Union
- Data Residency
- Company
---
