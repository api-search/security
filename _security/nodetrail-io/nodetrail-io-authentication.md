---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: nodetrail-io-feetrail-api-openapi.yml
  format: yaml
  label: Nodetrail Feetrail API
  slug: nodetrail-io-feetrail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodetrail-io/openapi/nodetrail-io-feetrail-api-openapi.yml
- filename: nodetrail-io-payee-api-openapi.yml
  format: yaml
  label: Nodetrail Payee API
  slug: nodetrail-io-payee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodetrail-io/openapi/nodetrail-io-payee-api-openapi.yml
- filename: nodetrail-io-solana-api-openapi.yml
  format: yaml
  label: Nodetrail Solana API
  slug: nodetrail-io-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodetrail-io/openapi/nodetrail-io-solana-api-openapi.yml
- filename: nodetrail-io-x402-api-openapi.yml
  format: yaml
  label: Nodetrail X402 API
  slug: nodetrail-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodetrail-io/openapi/nodetrail-io-x402-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Nodetrail Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nodetrail secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Nodetrail
provider_slug: nodetrail-io
scheme_count: 2
schemes:
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/nodetrail-io-feetrail-openapi.yml
  - openapi/nodetrail-io-openapi.yml
  type: apiKey
- description: 'Same API key sent as Authorization: Bearer nt_<id>_<secret>. Optional alternative to x402 payment.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/nodetrail-io-openapi.yml
  type: http
slug: nodetrail-io-authentication
source_filename: nodetrail-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/nodetrail-io-feetrail-openapi.yml, openapi/nodetrail-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/nodetrail-io-feetrail-openapi.yml\n  - openapi/nodetrail-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Same API key sent as Authorization: Bearer nt_<id>_<secret>. Optional alternative\n    to x402 payment.'\n  sources:\n  - openapi/nodetrail-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nodetrail-io/authentication/nodetrail-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Blockchain
- Cryptocurrency
- Token Scanning
- Wallets
- Risk Management
- x402
- MCP
- AI Agents
- Solana
---
