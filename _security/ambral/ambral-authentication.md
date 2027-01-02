---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ambral-inference-api-openapi.yml
  format: yaml
  label: Ambral Inference API
  slug: ambral-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-inference-api-openapi.yml
- filename: ambral-messages-api-openapi.yml
  format: yaml
  label: Ambral Messages API
  slug: ambral-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-messages-api-openapi.yml
- filename: ambral-runs-api-openapi.yml
  format: yaml
  label: Ambral Runs API
  slug: ambral-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-runs-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ambral Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ambral secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ambral
provider_slug: ambral
scheme_count: 2
schemes:
- description: An inference key, made on the API keys page of Ambral's app.
  name: bearer
  scheme: Bearer
  sources:
  - openapi/ambral-gateway-openapi.yml
  - openapi/ambral-report-openapi.yml
  type: http
- description: The Ambral inference key, the same key as the bearer, when no bearer is sent. Anthropic's SDK and Claude Code send their API key in this header.
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/ambral-gateway-openapi.yml
  type: apiKey
slug: ambral-authentication
source_filename: ambral-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.ambral.ai/api-reference/index.md\nderived_from: openapi/ambral-gateway-openapi.yml, openapi/ambral-report-openapi.yml\ndocs: https://docs.ambral.ai/api-reference/index.md\nkey_prefix: ak_live_\nkey_scope: 'One org per key; any key of an org can make a direct call of any model the org can call.'\nkey_management: 'Created on the API keys page of the web app (https://app.ambral.ai), shown once; revoke a leaked key there. `ambral keys list` lists names and starts, never secrets.'\nheader_rules: 'Every endpoint takes the key as `Authorization: Bearer`; only POST /v1/messages also takes it alone in x-api-key when no bearer is sent (Anthropic SDK / Claude Code). GET /v1/models takes only a bearer.'\nfailure: 'A request with no key, or one that isn''t a live key of an active org, is answered 401.'\noauth: 'none (no OAuth flows documented; the CLI signs in through the web app via `ambral login`)'\nsummary:\n  types:\n \
  \ - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: Bearer\n  description: An inference key, made on the API keys page of Ambral's app.\n  sources:\n  - openapi/ambral-gateway-openapi.yml\n  - openapi/ambral-report-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The Ambral inference key, the same key as the bearer, when no bearer is sent.\n    Anthropic's SDK and Claude Code send their API key in this header.\n  sources:\n  - openapi/ambral-gateway-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ambral/authentication/ambral-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- LLM Gateway
- Inference
- Model Routing
- Evaluation
- Prompt Optimization
- AI Agents
---
