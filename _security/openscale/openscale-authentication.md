---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: openscale-anthropic-messages-api-openapi.yml
  format: yaml
  label: OpenScale Anthropic Messages API
  slug: openscale-anthropic-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-anthropic-messages-api-openapi.yml
- filename: openscale-batch-api-openapi.yml
  format: yaml
  label: OpenScale Batch API
  slug: openscale-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-batch-api-openapi.yml
- filename: openscale-conversations-api-openapi.yml
  format: yaml
  label: OpenScale Conversations API
  slug: openscale-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-conversations-api-openapi.yml
- filename: openscale-models-api-openapi.yml
  format: yaml
  label: OpenScale Models API
  slug: openscale-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-models-api-openapi.yml
- filename: openscale-prompts-api-openapi.yml
  format: yaml
  label: OpenScale Prompts API
  slug: openscale-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-prompts-api-openapi.yml
- filename: openscale-responses-api-openapi.yml
  format: yaml
  label: OpenScale Responses API
  slug: openscale-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-responses-api-openapi.yml
- filename: openscale-chat-completions-api-openapi.yml
  format: yaml
  label: OpenScale Chat Completions API
  slug: openscale-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscale/openapi/openscale-chat-completions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OpenScale Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenScale secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OpenScale
provider_slug: openscale
scheme_count: 2
schemes:
- description: 'Your OpenScale API key: `sk-openscale-...` (pay as you go) or `sk-openscale-plan-...` (plan key).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/openscale-openapi.yml
  type: http
- description: Your OpenScale API key, as Anthropic SDKs send it. A Bearer token works too.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/openscale-openapi.yml
  type: apiKey
slug: openscale-authentication
source_filename: openscale-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://openscale.so/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your OpenScale API key: `sk-openscale-...` (pay as you go) or `sk-openscale-plan-...` (plan key).'\n  sources:\n  - openapi/openscale-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your OpenScale API key, as Anthropic SDKs send it. A Bearer token works too.\n  sources:\n  - openapi/openscale-openapi.yml\ndocs: https://openscale.so/docs#authentication\nkey_types:\n- prefix: sk-openscale-plan-\n  name: Plan key\n  note: covered by your plan on its included models while the plan is active, and never bill your balance\n- prefix: sk-openscale-\n  name: Pay-as-you-go key\n  note: bill your balance on every model, including the plan's models\n- name: Batch key\n  note: admitted only while the account has\
  \ used less than half of each per-minute budget\n  source: https://openscale.so/docs/rate-limits\nnotes:\n- Keys are shown once when created.\n- A missing, revoked or expired key returns 401; an expired key's error code is api_key_expired.\n- On the Anthropic endpoint, send the key as x-api-key or a Bearer token.\n"
source_yaml_url: https://artifacts.apis.io/openscale/authentication/openscale-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Inference
- LLM
- Open Models
- OpenAI-Compatible
- Anthropic Compatible
- Coding Agents
- Batch Processing
---
