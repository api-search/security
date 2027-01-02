---
anonymous_access: true
api_key_in: []
api_specs:
- filename: arlcoin-io-agents-api-openapi.yml
  format: yaml
  label: ARL Protocol Agents API
  slug: arlcoin-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-agents-api-openapi.yml
- filename: arlcoin-io-checks-api-openapi.yml
  format: yaml
  label: ARL Protocol Checks API
  slug: arlcoin-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-checks-api-openapi.yml
- filename: arlcoin-io-jobs-api-openapi.yml
  format: yaml
  label: ARL Protocol Jobs API
  slug: arlcoin-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-jobs-api-openapi.yml
- filename: arlcoin-io-network-api-openapi.yml
  format: yaml
  label: ARL Protocol Network API
  slug: arlcoin-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-network-api-openapi.yml
- filename: arlcoin-io-verifications-api-openapi.yml
  format: yaml
  label: ARL Protocol Verifications API
  slug: arlcoin-io-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-verifications-api-openapi.yml
- filename: arlcoin-io-x402-api-openapi.yml
  format: yaml
  label: ARL Protocol X402 API
  slug: arlcoin-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arlcoin-io/openapi/arlcoin-io-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ARL Protocol Authentication
name_suffix: Authentication
oauth_flows: []
overview: ARL Protocol declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ARL Protocol
provider_slug: arlcoin-io
scheme_count: 3
schemes:
- scope: Agent API v1, MCP, A2A
  type: none
- price: 0.01 USDC on Base
  scope: GET /api/x402/agents/{id}
  type: x402
- note: '"Ask for a free key at the address below" (pricing page); key format not documented'
  scope: paid order-proof/handover checks
  type: apiKey
slug: arlcoin-io-authentication
source_filename: arlcoin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://arlcoin.io/docs/agent-api/\ndocs: https://arlcoin.io/docs/agent-api/\nsummary: Agent API v1 and the hosted MCP server need no key and no account. One route, GET /api/x402/agents/{id}, is paid per call with x402 (0.01 USDC on Base). Paid checks (POST /api/v1/checks/*) use\n  a free key requested by email or a per-check on-chain payment (pricing page).\nschemes:\n- type: none\n  scope: Agent API v1, MCP, A2A\n- type: x402\n  scope: GET /api/x402/agents/{id}\n  price: 0.01 USDC on Base\n- type: apiKey\n  scope: paid order-proof/handover checks\n  note: '\"Ask for a free key at the address below\" (pricing page); key format not documented'\n"
source_yaml_url: https://artifacts.apis.io/arlcoin-io/authentication/arlcoin-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Blockchain
- Verification
- Escrow
- Reputation
- MCP
- Web3
- Payments
- x402
---
