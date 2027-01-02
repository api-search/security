---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: agenticsettle-io-bonus-api-openapi.yml
  format: yaml
  label: AgenticSettle Bonus API
  slug: agenticsettle-io-bonus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-bonus-api-openapi.yml
- filename: agenticsettle-io-healthz-api-openapi.yml
  format: yaml
  label: AgenticSettle Healthz API
  slug: agenticsettle-io-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-healthz-api-openapi.yml
- filename: agenticsettle-io-history-api-openapi.yml
  format: yaml
  label: AgenticSettle History API
  slug: agenticsettle-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-history-api-openapi.yml
- filename: agenticsettle-io-public-api-openapi.yml
  format: yaml
  label: AgenticSettle Public API
  slug: agenticsettle-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-public-api-openapi.yml
- filename: agenticsettle-io-signup-api-openapi.yml
  format: yaml
  label: AgenticSettle Signup API
  slug: agenticsettle-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-signup-api-openapi.yml
- filename: agenticsettle-io-verifications-api-openapi.yml
  format: yaml
  label: AgenticSettle Verifications API
  slug: agenticsettle-io-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-verifications-api-openapi.yml
- filename: agenticsettle-io-verify-api-openapi.yml
  format: yaml
  label: AgenticSettle Verify API
  slug: agenticsettle-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-verify-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AgenticSettle Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgenticSettle secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AgenticSettle
provider_slug: agenticsettle-io
scheme_count: 1
schemes:
- description: Free key from POST /v2/signup. Routes without this requirement are called without a key.
  in: header
  name: ApiKey
  parameter: x-api-key
  sources:
  - openapi/agenticsettle-io-openapi.yml
  type: apiKey
slug: agenticsettle-io-authentication
source_filename: agenticsettle-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/agenticsettle-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Free key from POST /v2/signup. Routes without this requirement are called without\n    a key.\n  sources:\n  - openapi/agenticsettle-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/agenticsettle-io/authentication/agenticsettle-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AI Agents
- Verification
- Agentic Payments
- MCP
- LLM Evaluation
- Fact Checking
- x402
---
