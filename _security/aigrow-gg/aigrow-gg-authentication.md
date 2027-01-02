---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aigrow-gg-openapi.yml
  format: yaml
  label: AIGROW AI API
  slug: aigrow-gg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigrow-gg/openapi/aigrow-gg-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: AIGROW Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIGROW secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AIGROW
provider_slug: aigrow-gg
scheme_count: 2
schemes:
- description: 'The key, starting with ag_, as Authorization: Bearer. Accepted on every path but /v1/keys, which takes a management key.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/aigrow-gg-openapi.yml
  type: http
- description: The same key in the x-api-key header, as Anthropic SDKs send it. Accepted on the same paths.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/aigrow-gg-openapi.yml
  type: apiKey
slug: aigrow-gg-authentication
source_filename: aigrow-gg-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/aigrow-gg-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'The key, starting with ag_, as Authorization: Bearer. Accepted on every path\n    but /v1/keys, which takes a management key.'\n  sources:\n  - openapi/aigrow-gg-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same key in the x-api-key header, as Anthropic SDKs send it. Accepted on\n    the same paths.\n  sources:\n  - openapi/aigrow-gg-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aigrow-gg/authentication/aigrow-gg-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- LLM
- API Gateway
- Generative AI
- Model Routing
- Company
---
