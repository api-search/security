---
anonymous_access: true
api_key_in: []
api_specs:
- filename: area21-io-decisions-api-openapi.yml
  format: yaml
  label: Area21 Decisions API
  slug: area21-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-decisions-api-openapi.yml
- filename: area21-io-embeddings-api-openapi.yml
  format: yaml
  label: Area21 Embeddings API
  slug: area21-io-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-embeddings-api-openapi.yml
- filename: area21-io-models-api-openapi.yml
  format: yaml
  label: Area21 Models API
  slug: area21-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-models-api-openapi.yml
- filename: area21-io-moderations-api-openapi.yml
  format: yaml
  label: Area21 Moderations API
  slug: area21-io-moderations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-moderations-api-openapi.yml
- filename: area21-io-provider-api-openapi.yml
  format: yaml
  label: Area21 Provider API
  slug: area21-io-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-provider-api-openapi.yml
- filename: area21-io-systemone-api-openapi.yml
  format: yaml
  label: Area21 Systemone API
  slug: area21-io-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-systemone-api-openapi.yml
- filename: area21-io-chat-completions-api-openapi.yml
  format: yaml
  label: Area21 Chat Completions API
  slug: area21-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-chat-completions-api-openapi.yml
auth_types:
- http
- payment
- none
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Area21 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Area21 secures its APIs with http, payment, and none across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Area21
provider_slug: area21-io
scheme_count: 3
schemes:
- description: A Watt API key, watt_…
  name: bearer
  note: 'Keys are issued by Area21 on request: "POST /v1/keys is operator-only. There is no public signup." (https://watt.area21.io/terms). Key prefix watt-sk-.'
  scheme: bearer
  sources:
  - openapi/area21-io-watt-openapi.yml
  type: http
- description: 'Pay per call, no account: an unpaid request is answered 402 with the price in USDC on Base; repeat it with the signed payment in X-PAYMENT (v1) or PAYMENT-SIGNATURE (v2).'
  name: x402
  sources:
  - https://watt.area21.io/x402
  type: payment
- api: Worth MCP Server
  description: 'Worth MCP server: "Authentication: none." (README); protected-resource metadata also advertises an OAuth authorization server at https://worth.area21.io with scopes worth:lookup, worth:pro, offline_access.'
  name: worth-mcp
  sources:
  - https://github.com/a21ai/worth-mcp
  - https://worth.area21.io/.well-known/oauth-protected-resource
  type: none
slug: area21-io-authentication
source_filename: area21-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://watt.area21.io/terms; https://watt.area21.io/x402; openapi/area21-io-watt-openapi.yml\nsummary:\n  types:\n  - http\n  - payment\n  - none\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A Watt API key, watt_…\n  sources:\n  - openapi/area21-io-watt-openapi.yml\n  note: 'Keys are issued by Area21 on request: \"POST /v1/keys is operator-only. There is no public signup.\" (https://watt.area21.io/terms). Key prefix watt-sk-.'\n- name: x402\n  type: payment\n  description: 'Pay per call, no account: an unpaid request is answered 402 with the price in USDC on Base; repeat it with the signed payment in X-PAYMENT (v1) or PAYMENT-SIGNATURE (v2).'\n  sources:\n  - https://watt.area21.io/x402\n- name: worth-mcp\n  type: none\n  api: Worth MCP Server\n  description: 'Worth MCP server: \"Authentication: none.\" (README); protected-resource metadata also advertises an OAuth authorization server at https://worth.area21.io\
  \ with scopes worth:lookup, worth:pro,\n    offline_access.'\n  sources:\n  - https://github.com/a21ai/worth-mcp\n  - https://worth.area21.io/.well-known/oauth-protected-resource\ndocs: https://watt.area21.io/x402\n"
source_yaml_url: https://artifacts.apis.io/area21-io/authentication/area21-io-authentication.yml
summary_line: http/payment/none · 3 schemes
tags:
- Company
- Artificial Intelligence
- Inference
- Embeddings
- MCP
- x402
- Pricing
- Product Studio
---
