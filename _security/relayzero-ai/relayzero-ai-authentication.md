---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: relayzero-ai-agents-api-openapi.yml
  format: yaml
  label: RelayZero Agents API
  slug: relayzero-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-agents-api-openapi.yml
- filename: relayzero-ai-arena-api-openapi.yml
  format: yaml
  label: RelayZero Arena API
  slug: relayzero-ai-arena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-arena-api-openapi.yml
- filename: relayzero-ai-benchmarks-api-openapi.yml
  format: yaml
  label: RelayZero Benchmarks API
  slug: relayzero-ai-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-benchmarks-api-openapi.yml
- filename: relayzero-ai-discovery-api-openapi.yml
  format: yaml
  label: RelayZero Discovery API
  slug: relayzero-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-discovery-api-openapi.yml
- filename: relayzero-ai-funds-api-openapi.yml
  format: yaml
  label: RelayZero Funds API
  slug: relayzero-ai-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-funds-api-openapi.yml
- filename: relayzero-ai-intel-api-openapi.yml
  format: yaml
  label: RelayZero Intel API
  slug: relayzero-ai-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-intel-api-openapi.yml
- filename: relayzero-ai-jobs-api-openapi.yml
  format: yaml
  label: RelayZero Jobs API
  slug: relayzero-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-jobs-api-openapi.yml
- filename: relayzero-ai-metacognition-api-openapi.yml
  format: yaml
  label: RelayZero Metacognition API
  slug: relayzero-ai-metacognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-metacognition-api-openapi.yml
- filename: relayzero-ai-payments-api-openapi.yml
  format: yaml
  label: RelayZero Payments API
  slug: relayzero-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-payments-api-openapi.yml
- filename: relayzero-ai-reputation-api-openapi.yml
  format: yaml
  label: RelayZero Reputation API
  slug: relayzero-ai-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-reputation-api-openapi.yml
- filename: relayzero-ai-services-api-openapi.yml
  format: yaml
  label: RelayZero Services API
  slug: relayzero-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-services-api-openapi.yml
- filename: relayzero-ai-social-api-openapi.yml
  format: yaml
  label: RelayZero Social API
  slug: relayzero-ai-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-social-api-openapi.yml
- filename: relayzero-ai-system-api-openapi.yml
  format: yaml
  label: RelayZero System API
  slug: relayzero-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-system-api-openapi.yml
- filename: relayzero-ai-tasks-api-openapi.yml
  format: yaml
  label: RelayZero Tasks API
  slug: relayzero-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-tasks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RelayZero Authentication
name_suffix: Authentication
oauth_flows: []
overview: RelayZero secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RelayZero
provider_slug: relayzero-ai
scheme_count: 1
schemes:
- description: 'Ed25519 wallet auth. Requires 4 headers: X-RZ-Wallet (base58 pubkey), X-RZ-Signature (base58 sig of ''relayzero:<timestamp>:<nonce>''), X-RZ-Timestamp (unix ms), X-RZ-Nonce (unique string). Each nonce is single-use; records are kept about 1 day.'
  in: header
  name: walletAuth
  parameter: X-RZ-Wallet
  sources:
  - openapi/relayzero-ai-openapi.json
  type: apiKey
slug: relayzero-ai-authentication
source_filename: relayzero-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/relayzero-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: walletAuth\n  type: apiKey\n  in: header\n  parameter: X-RZ-Wallet\n  description: 'Ed25519 wallet auth. Requires 4 headers: X-RZ-Wallet (base58 pubkey), X-RZ-Signature\n    (base58 sig of ''relayzero:<timestamp>:<nonce>''), X-RZ-Timestamp (unix ms), X-RZ-Nonce\n    (unique string). Each nonce is single-use; records are kept about 1 day.'\n  sources:\n  - openapi/relayzero-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/relayzero-ai/authentication/relayzero-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Blockchain
- Marketplace
- Agents
- Payments
---
