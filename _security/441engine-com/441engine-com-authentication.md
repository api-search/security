---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: 441engine-com-weather-api-openapi.yml
  format: yaml
  label: 441 Weather API
  slug: 441-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-weather-api-openapi.yml
- filename: 441engine-com-compute-api-openapi.yml
  format: yaml
  label: 441 Engine Compute API
  slug: 441engine-com-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-compute-api-openapi.yml
- filename: 441engine-com-flux-api-openapi.yml
  format: yaml
  label: 441 Engine Flux API
  slug: 441engine-com-flux-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-flux-api-openapi.yml
- filename: 441engine-com-gratuit-api-openapi.yml
  format: yaml
  label: 441 Engine Gratuit API
  slug: 441engine-com-gratuit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-gratuit-api-openapi.yml
- filename: 441engine-com-seal-api-openapi.yml
  format: yaml
  label: 441 Engine Seal API
  slug: 441engine-com-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-seal-api-openapi.yml
- filename: 441engine-com-sources-api-openapi.yml
  format: yaml
  label: 441 Engine Sources API
  slug: 441engine-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-sources-api-openapi.yml
- filename: 441engine-com-verify-spot-api-openapi.yml
  format: yaml
  label: 441 Engine Verify Spot API
  slug: 441engine-com-verify-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-verify-spot-api-openapi.yml
- filename: 441engine-com-health-api-openapi.yml
  format: yaml
  label: 441 Engine Health API
  slug: 441engine-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-health-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 441 Engine Authentication
name_suffix: Authentication
oauth_flows: []
overview: 441 Engine secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 441 Engine
provider_slug: 441engine-com
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/441engine-com-nexus-verify-api-openapi.yml
  - openapi/441engine-com-weather-api-openapi.yml
  type: apiKey
slug: 441engine-com-authentication
source_filename: 441engine-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: openapi/441engine-com-nexus-verify-api-openapi.yml, openapi/441engine-com-weather-api-openapi.yml, https://441engine.com/llms.txt, https://441engine.com/services/pass/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/441engine-com-nexus-verify-api-openapi.yml\n  - openapi/441engine-com-weather-api-openapi.yml\ndocs: https://441engine.com/llms.txt\nnotes:\n- 'llms.txt: \"All paid endpoints require header `x-api-key: <key>`; request a key via the service page.\"'\n- Unpaid calls receive HTTP 402 with payment instructions; the x402 routes (data, signal, verify, hf) accept an X-PAYMENT header after a 402 challenge per https://data.441engine.com/llms.txt.\n- Keys are issued per service, as a 5-credit free trial, or as a monthly pass key (prefixes 441trial_/441key_/441pass_ per https://arena.441engine.com/.well-known/mcp.json).\n\
  - The M441-SEAL spec references ApiKeyAuth in operation security but does not declare it under components.securitySchemes.\npayment_gate:\n  type: x402 / HTTP 402\n  evidence: https://data.441engine.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/441engine-com/authentication/441engine-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AI Agents
- x402
- Solana
- Payments
- Weather
- Cryptocurrency
- Chess
---
