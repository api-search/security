---
anonymous_access: true
api_key_in: []
api_specs:
- filename: appin60-com-address-api-openapi.yml
  format: yaml
  label: ContractLens Address API
  slug: appin60-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-address-api-openapi.yml
- filename: appin60-com-audit-api-openapi.yml
  format: yaml
  label: ContractLens Audit API
  slug: appin60-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-audit-api-openapi.yml
- filename: appin60-com-gas-api-openapi.yml
  format: yaml
  label: ContractLens Gas API
  slug: appin60-com-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-gas-api-openapi.yml
- filename: appin60-com-monitor-api-openapi.yml
  format: yaml
  label: ContractLens Monitor API
  slug: appin60-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-monitor-api-openapi.yml
- filename: appin60-com-payability-api-openapi.yml
  format: yaml
  label: ContractLens Payability API
  slug: appin60-com-payability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-payability-api-openapi.yml
- filename: appin60-com-preview-api-openapi.yml
  format: yaml
  label: ContractLens Preview API
  slug: appin60-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-preview-api-openapi.yml
- filename: appin60-com-sample-api-openapi.yml
  format: yaml
  label: ContractLens Sample API
  slug: appin60-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-sample-api-openapi.yml
- filename: appin60-com-scan-api-openapi.yml
  format: yaml
  label: ContractLens Scan API
  slug: appin60-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-scan-api-openapi.yml
- filename: appin60-com-token-api-openapi.yml
  format: yaml
  label: ContractLens Token API
  slug: appin60-com-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-token-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ContractLens Authentication
name_suffix: Authentication
oauth_flows: []
overview: ContractLens declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ContractLens
provider_slug: appin60-com
scheme_count: 2
schemes:
- applies_to: all operations and the MCP server
  name: anonymous
  type: none
- in: header
  name: x402 payment
  note: Payment authorization per call, not identity; networks eip155:8453 and eip155:42161 per x402.json
  type: x402
slug: appin60-com-authentication
source_filename: appin60-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://contractlens-api.appin60.com/llms.txt\ndocs: https://contractlens-api.appin60.com/llms.txt\nsummary: No authentication. Access to paid operations is by x402 per-call payment (HTTP 402, USDC on Base or Arbitrum); the OpenAPI declares no securitySchemes and the remote MCP answered anonymously.\nschemes:\n- type: none\n  name: anonymous\n  applies_to: all operations and the MCP server\n- type: x402\n  name: x402 payment\n  in: header\n  note: Payment authorization per call, not identity; networks eip155:8453 and eip155:42161 per x402.json\n"
source_yaml_url: https://artifacts.apis.io/appin60-com/authentication/appin60-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Blockchain
- Smart Contracts
- Security
- Cryptocurrency
- x402
- MCP
- AI Agents
- Ethereum
- Risk Analysis
---
