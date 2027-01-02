---
anonymous_access: true
api_key_in:
- header
api_specs:
- filename: cetech-ai-agent-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Agent API
  slug: cetech-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-agent-api-openapi.yml
- filename: cetech-ai-health-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Health API
  slug: cetech-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-health-api-openapi.yml
- filename: cetech-ai-status-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Status API
  slug: cetech-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-status-api-openapi.yml
- filename: cetech-ai-tools-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Tools API
  slug: cetech-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-tools-api-openapi.yml
- filename: cetech-ai-validation-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Validation API
  slug: cetech-ai-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-validation-api-openapi.yml
- filename: cetech-ai-verdict-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Verdict API
  slug: cetech-ai-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-verdict-api-openapi.yml
- filename: cetech-ai-verify-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Verify API
  slug: cetech-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-verify-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Cyan Eclipse Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cyan Eclipse Technologies secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Cyan Eclipse Technologies
provider_slug: cetech-ai
scheme_count: 3
schemes:
- apis:
  - Cyan Eclipse Ground-Truth API
  description: Your API key, sent in the X-API-Key header. Required for every route except GET /health.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/cetech-ai-ground-truth-api-openapi.yml
  type: apiKey
- description: 'Agent buyers can skip keys entirely on the paid endpoints: they speak the x402 protocol and settle per call in USDC on Base mainnet (network eip155:8453) — request any /v1/paid/tools/ endpoint without a key to receive the payment challenge.'
  name: x402
  sources:
  - https://connect.cetech.ai/gt-api/llms.txt
  type: payment
- description: Trust API (https://cetech.ai/trust) and the Catalog, Trust, Bazaar and Verbatim MCP servers require no key.
  name: none
  sources:
  - https://cetech.ai/trust/
  - https://cetech.ai/.well-known/mcp/server-card.json
  type: none
slug: cetech-ai-authentication
source_filename: cetech-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://connect.cetech.ai/gt-api/llms.txt\n- openapi/cetech-ai-ground-truth-api-openapi.yml\n- https://cetech.ai/trust/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your API key, sent in the X-API-Key header. Required for every route except GET /health.\n  sources:\n  - openapi/cetech-ai-ground-truth-api-openapi.yml\n  apis:\n  - Cyan Eclipse Ground-Truth API\n- name: x402\n  type: payment\n  description: 'Agent buyers can skip keys entirely on the paid endpoints: they speak the x402 protocol and settle\n    per call in USDC on Base mainnet (network eip155:8453) — request any /v1/paid/tools/ endpoint without a key\n    to receive the payment challenge.'\n  sources:\n  - https://connect.cetech.ai/gt-api/llms.txt\n- name: none\n  type: none\n  description: Trust API (https://cetech.ai/trust) and the Catalog, Trust,\
  \ Bazaar and Verbatim MCP servers require\n    no key.\n  sources:\n  - https://cetech.ai/trust/\n  - https://cetech.ai/.well-known/mcp/server-card.json\ndocs: https://connect.cetech.ai/gt-api/llms.txt\nkey_issuance: Free pilot keys are issued on request (pilot intake at https://cetech.ai/index.html#pilot, or info@cetech.ai).\n"
source_yaml_url: https://artifacts.apis.io/cetech-ai/authentication/cetech-ai-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- Provenance
- Sanctions Screening
- MCP
- Agentic Payments
- Data Verification
- Compliance
- Procurement
- Product Recalls
- x402
---
