---
anonymous_access: false
api_key_in: []
api_specs:
- filename: govparse-io-openapi-generated.yml
  format: yaml
  label: ParseData Agent Gateway API
  slug: agent-gateway
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govparse-io/openapi/_ae-authored/govparse-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ParseData Authentication
name_suffix: Authentication
oauth_flows: []
overview: ParseData declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ParseData
provider_slug: govparse-io
scheme_count: 3
schemes:
- description: 'Send your key as an x-api-key request header (or Authorization: Bearer) on any gateway path. Keys are shown once at checkout and can be rotated from your account page.'
  evidence: https://parsedata.io/data/api
  in: header
  key_prefix: gpk_live_
  name: x-api-key
  type: apiKey
- description: 'The same account key as Authorization: Bearer.'
  evidence: https://parsedata.io/data/api
  scheme: bearer
  type: http
- description: 'No-account alternative: an unpaid request returns 402 with a PAYMENT-REQUIRED header (base64 x402 v2 challenge, Base and Solana USDC options); the client retries with PAYMENT-SIGNATURE and receives a PAYMENT-RESPONSE receipt.'
  evidence: https://parsedata.io/data/x402
  type: x402
slug: govparse-io-authentication
source_filename: govparse-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ParseData authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://parsedata.io/data/api\ndocs: https://parsedata.io/data/api\nschemes:\n- type: apiKey\n  in: header\n  name: x-api-key\n  description: 'Send your key as an x-api-key request header (or Authorization: Bearer) on any gateway path. Keys are shown once at checkout and can be rotated from your account page.'\n  key_prefix: gpk_live_\n  evidence: https://parsedata.io/data/api\n- type: http\n  scheme: bearer\n  description: 'The same account key as Authorization: Bearer.'\n  evidence: https://parsedata.io/data/api\n- type: x402\n  description: 'No-account alternative: an unpaid request returns 402 with a PAYMENT-REQUIRED header (base64 x402 v2 challenge, Base and Solana USDC options); the client retries with PAYMENT-SIGNATURE and receives a PAYMENT-RESPONSE receipt.'\n  evidence: https://parsedata.io/data/x402\npublic:\n- GET /v1/catalog\n- MCP tools/list\nnote: 'tools/list and the catalog are\
  \ public; every priced call needs the key (or an x402 payment). SaaS keys are a separate unmetered key class (billing_mode: saas).'\n"
source_yaml_url: https://artifacts.apis.io/govparse-io/authentication/govparse-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Government Data
- Public Records
- Sales Intelligence
- Lead Generation
- MCP
- x402
- Data Feed
- Compliance Screening
---
