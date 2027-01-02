---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: oro-ai-auth-api-openapi.yml
  format: yaml
  label: ORO AI Auth API
  slug: oro-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-auth-api-openapi.yml
- filename: oro-ai-health-api-openapi.yml
  format: yaml
  label: ORO AI Health API
  slug: oro-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-health-api-openapi.yml
- filename: oro-ai-miner-api-openapi.yml
  format: yaml
  label: ORO AI Miner API
  slug: oro-ai-miner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-miner-api-openapi.yml
- filename: oro-ai-public-api-openapi.yml
  format: yaml
  label: ORO AI Public API
  slug: oro-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-public-api-openapi.yml
- filename: oro-ai-validator-api-openapi.yml
  format: yaml
  label: ORO AI Validator API
  slug: oro-ai-validator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-validator-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: derived
name: ORO AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ORO AI secures its APIs with apiKey and http across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ORO AI
provider_slug: oro-ai
scheme_count: 5
schemes:
- description: Wallet session token from POST /v1/auth/session.
  name: SessionBearer
  scheme: bearer
  sources:
  - openapi/oro-ai-openapi.yml
  type: http
- in: header
  name: X-Hotkey
  parameter: X-Hotkey
  sources:
  - openapi/oro-ai-openapi.yml
  type: apiKey
- in: header
  name: X-Timestamp
  parameter: X-Timestamp
  sources:
  - openapi/oro-ai-openapi.yml
  type: apiKey
- in: header
  name: X-Nonce
  parameter: X-Nonce
  sources:
  - openapi/oro-ai-openapi.yml
  type: apiKey
- in: header
  name: X-Signature
  parameter: X-Signature
  sources:
  - openapi/oro-ai-openapi.yml
  type: apiKey
slug: oro-ai-authentication
source_filename: oro-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/oro-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: SessionBearer\n  type: http\n  scheme: bearer\n  description: Wallet session token from POST /v1/auth/session.\n  sources:\n  - openapi/oro-ai-openapi.yml\n- name: X-Hotkey\n  type: apiKey\n  in: header\n  parameter: X-Hotkey\n  sources:\n  - openapi/oro-ai-openapi.yml\n- name: X-Timestamp\n  type: apiKey\n  in: header\n  parameter: X-Timestamp\n  sources:\n  - openapi/oro-ai-openapi.yml\n- name: X-Nonce\n  type: apiKey\n  in: header\n  parameter: X-Nonce\n  sources:\n  - openapi/oro-ai-openapi.yml\n- name: X-Signature\n  type: apiKey\n  in: header\n  parameter: X-Signature\n  sources:\n  - openapi/oro-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/oro-ai/authentication/oro-ai-authentication.yml
summary_line: apiKey/http · 5 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Benchmarks
- Evaluation
- Simulation
- Bittensor
- Research
---
