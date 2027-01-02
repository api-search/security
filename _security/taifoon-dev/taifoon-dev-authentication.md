---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: taifoon-dev-agents-api-openapi.yml
  format: yaml
  label: Taifoon Agents API
  slug: taifoon-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-agents-api-openapi.yml
- filename: taifoon-dev-bridge-api-openapi.yml
  format: yaml
  label: Taifoon Bridge API
  slug: taifoon-dev-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-bridge-api-openapi.yml
- filename: taifoon-dev-chain-api-openapi.yml
  format: yaml
  label: Taifoon Chain API
  slug: taifoon-dev-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-chain-api-openapi.yml
- filename: taifoon-dev-commerce-api-openapi.yml
  format: yaml
  label: Taifoon Commerce API
  slug: taifoon-dev-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-commerce-api-openapi.yml
- filename: taifoon-dev-jev-api-openapi.yml
  format: yaml
  label: Taifoon Jev API
  slug: taifoon-dev-jev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-jev-api-openapi.yml
- filename: taifoon-dev-pipe-api-openapi.yml
  format: yaml
  label: Taifoon Pipe API
  slug: taifoon-dev-pipe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-pipe-api-openapi.yml
- filename: taifoon-dev-proof-api-openapi.yml
  format: yaml
  label: Taifoon Proof API
  slug: taifoon-dev-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-proof-api-openapi.yml
- filename: taifoon-dev-root-api-openapi.yml
  format: yaml
  label: Taifoon Root API
  slug: taifoon-dev-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-root-api-openapi.yml
- filename: taifoon-dev-routes-api-openapi.yml
  format: yaml
  label: Taifoon Routes API
  slug: taifoon-dev-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-dev/openapi/taifoon-dev-routes-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Taifoon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Taifoon secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Taifoon
provider_slug: taifoon-dev
scheme_count: 2
schemes:
- description: A relayer key (tfr_…), minted by the operator. GET /v1/relayer/whoami tests one and lists what it may call.
  in: header
  name: RelayerKey
  parameter: X-API-Key
  sources:
  - openapi/taifoon-dev-openapi.yml
  type: apiKey
- description: The operator’s token, for the few writes nobody else may make (POST judge/study, onboarding/refresh?force=1).
  in: header
  name: OperatorToken
  parameter: x-operator-token
  sources:
  - openapi/taifoon-dev-openapi.yml
  type: apiKey
slug: taifoon-dev-authentication
source_filename: taifoon-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/taifoon-dev-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: RelayerKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: A relayer key (tfr_…), minted by the operator. GET /v1/relayer/whoami tests one\n    and lists what it may call.\n  sources:\n  - openapi/taifoon-dev-openapi.yml\n- name: OperatorToken\n  type: apiKey\n  in: header\n  parameter: x-operator-token\n  description: The operator’s token, for the few writes nobody else may make (POST judge/study,\n    onboarding/refresh?force=1).\n  sources:\n  - openapi/taifoon-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/taifoon-dev/authentication/taifoon-dev-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- AI Agents
- Agent Coordination
- Blockchain
- Cross-Chain Proofs
- MCP
- A2A
- x402
---
