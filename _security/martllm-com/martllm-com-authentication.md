---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: martllm-com-openapi.yml
  format: yaml
  label: MartLLM API
  slug: martllm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/martllm-com/openapi/martllm-com-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: MartLLM Authentication
name_suffix: Authentication
oauth_flows: []
overview: MartLLM secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: MartLLM
provider_slug: martllm-com
scheme_count: 2
schemes:
- bearerFormat: ull_…
  description: 'A MartLLM API key (`ull_…`) from https://martllm.com/dashboard/keys: `Authorization: Bearer ull_…`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/martllm-com-openapi.yml
  type: http
- description: The same key in Anthropic's header.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/martllm-com-openapi.yml
  type: apiKey
slug: martllm-com-authentication
source_filename: martllm-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/martllm-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ull_…\n  description: 'A MartLLM API key (`ull_…`) from https://martllm.com/dashboard/keys: `Authorization:\n    Bearer ull_…`.'\n  sources:\n  - openapi/martllm-com-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same key in Anthropic's header.\n  sources:\n  - openapi/martllm-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/martllm-com/authentication/martllm-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- LLM
- API Gateway
- Generative AI
- Model Routing
- OpenAI-Compatible
- MCP
---
