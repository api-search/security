---
anonymous_access: true
api_key_in: []
api_specs:
- filename: thx93-dev-evidence-api-openapi.yml
  format: yaml
  label: THX93 Evidence API
  slug: thx93-dev-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-evidence-api-openapi.yml
- filename: thx93-dev-mcp-api-openapi.yml
  format: yaml
  label: THX93 MCP API
  slug: thx93-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-mcp-api-openapi.yml
- filename: thx93-dev-weather-api-openapi.yml
  format: yaml
  label: THX93 Weather API
  slug: thx93-dev-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-weather-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: THX93 Authentication
name_suffix: Authentication
oauth_flows: []
overview: THX93 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: THX93
provider_slug: thx93-dev
scheme_count: 2
schemes:
- description: Paid routes answer 402 PAYMENT_REQUIRED without payment; the client retries with a signed x402 payment (scheme exact, USDC on Base eip155:8453, amount 10000 = $0.01, facilitator https://facilitator.payai.network). No API key, account or signup.
  name: x402 payment
  type: x402
  x402Version: 2
- description: Discovery documents, /health, /demo, preview routes and MCP initialize/tools/list need no credentials.
  type: none
slug: thx93-dev-authentication
source_filename: thx93-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Agent Evidence API authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://agent-evidence.thx93.dev/.well-known/x402\n- https://agent-evidence.thx93.dev/llms.txt\nschemes:\n- type: x402\n  name: x402 payment\n  description: Paid routes answer 402 PAYMENT_REQUIRED without payment; the client retries with a signed x402 payment (scheme exact, USDC on Base eip155:8453, amount 10000 = $0.01, facilitator https://facilitator.payai.network). No API key, account or signup.\n  x402Version: 2\n- type: none\n  description: Discovery documents, /health, /demo, preview routes and MCP initialize/tools/list need no credentials.\ndocs: https://agent-evidence.thx93.dev/llms.txt\nnotes: The OpenAPI declares no securitySchemes; payment terms are carried per operation in x-payment-info and in /.well-known/x402.\n"
source_yaml_url: https://artifacts.apis.io/thx93-dev/authentication/thx93-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Claim Verification
- Fact Checking
- MCP
- x402
- Micropayments
- Weather
- Web Evidence
---
