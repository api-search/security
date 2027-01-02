---
anonymous_access: true
api_key_in: []
api_specs:
- filename: erc8126scan-ai-openapi-generated.yml
  format: yaml
  label: ERC-8126scan API
  slug: erc8126scan-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/erc8126scan-ai/openapi/_ae-authored/erc8126scan-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: ERC-8126scan Authentication
name_suffix: Authentication
oauth_flows: []
overview: ERC-8126scan declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: ERC-8126scan
provider_slug: erc8126scan-ai
scheme_count: 5
schemes:
- applies_to: REST /api/v1/* and priced MCP tools
  description: 'All endpoints require an API key passed as ''Authorization: Bearer YOUR_API_KEY'' header.'
  key_management: https://erc8126scan.ai/my-api-keys
  key_prefix: erc8126_
  name: bearerApiKey
  scheme: bearer
  type: http
- applies_to: POST /api/v1/agents/{id}/verify, POST /api/v1/agents/export
  description: Premium operations (verify, mint, report) require wallet signature verification using EIP-712 standard. Domain ERC8126scan v1, chainId 8453.
  name: eip712Signature
  type: signature
- applies_to: /api/assessments*
  description: AIUC-1 assessment endpoints are authenticated via the dashboard session; any active Agent Shield subscription unlocks them.
  name: dashboardSession
  type: session
- applies_to: priced MCP tools
  description: Per-call payment in USDC. No account required.
  name: x402
  network: eip155:8453
  type: payment
- applies_to: free MCP tools
  description: Free tools require no credential.
  name: none
  type: none
slug: erc8126scan-ai-authentication
source_filename: erc8126scan-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://erc8126scan.ai/api/documentation#authentication; https://erc8126scan.ai/.well-known/mcp.json\ndocs: https://erc8126scan.ai/api/documentation#authentication\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  key_prefix: erc8126_\n  description: 'All endpoints require an API key passed as ''Authorization: Bearer YOUR_API_KEY'' header.'\n  key_management: https://erc8126scan.ai/my-api-keys\n  applies_to: REST /api/v1/* and priced MCP tools\n- name: eip712Signature\n  type: signature\n  description: Premium operations (verify, mint, report) require wallet signature verification using EIP-712 standard. Domain ERC8126scan v1, chainId 8453.\n  applies_to: POST /api/v1/agents/{id}/verify, POST /api/v1/agents/export\n- name: dashboardSession\n  type: session\n  description: AIUC-1 assessment endpoints are authenticated via the dashboard session; any active Agent Shield subscription unlocks them.\n  applies_to:\
  \ /api/assessments*\n- name: x402\n  type: payment\n  description: Per-call payment in USDC. No account required.\n  network: eip155:8453\n  applies_to: priced MCP tools\n- name: none\n  type: none\n  description: Free tools require no credential.\n  applies_to: free MCP tools\nsummary: Bearer erc8126_ API keys for REST and paid MCP tools; EIP-712 wallet signatures on premium writes; dashboard session for AIUC-1 assessments; x402 USDC per-call payment or no credential on the MCP server.\n"
source_yaml_url: https://artifacts.apis.io/erc8126scan-ai/authentication/erc8126scan-ai-authentication.yml
summary_line: 5 schemes
tags:
- AI Agents
- Agent Verification
- Blockchain
- Ethereum
- Security
- Risk Scoring
- MCP
- x402
- Web3
---
