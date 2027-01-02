---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: free3d-io-model-api-openapi.yml
  format: yaml
  label: Free3D.io Model API
  slug: free3d-io-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free3d-io/openapi/free3d-io-model-api-openapi.yml
- filename: free3d-io-x402-api-openapi.yml
  format: yaml
  label: Free3D.io X402 API
  slug: free3d-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free3d-io/openapi/free3d-io-x402-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: Free3D.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Free3D.io secures its APIs with apiKey across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Free3D.io
provider_slug: free3d-io
scheme_count: 4
schemes:
- description: x402 v2 EIP-3009 PaymentPayload (base64 JSON)
  in: header
  name: PaymentSignature
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/free3d-io-openapi.yml
  type: apiKey
- description: 'Legacy: <tx_hash>:<network>'
  in: header
  name: XPayment
  parameter: X-Payment
  sources:
  - openapi/free3d-io-openapi.yml
  type: apiKey
- description: Subscription API key (x402_...)
  in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/free3d-io-openapi.yml
  type: apiKey
- description: One-time token from POST /x402/verify
  in: header
  name: AccessToken
  parameter: X-Access-Token
  sources:
  - openapi/free3d-io-openapi.yml
  type: apiKey
slug: free3d-io-authentication
source_filename: free3d-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/free3d-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: PaymentSignature\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: x402 v2 EIP-3009 PaymentPayload (base64 JSON)\n  sources:\n  - openapi/free3d-io-openapi.yml\n- name: XPayment\n  type: apiKey\n  in: header\n  parameter: X-Payment\n  description: 'Legacy: <tx_hash>:<network>'\n  sources:\n  - openapi/free3d-io-openapi.yml\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Subscription API key (x402_...)\n  sources:\n  - openapi/free3d-io-openapi.yml\n- name: AccessToken\n  type: apiKey\n  in: header\n  parameter: X-Access-Token\n  description: One-time token from POST /x402/verify\n  sources:\n  - openapi/free3d-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/free3d-io/authentication/free3d-io-authentication.yml
summary_line: apiKey · 4 schemes
tags:
- Company
- 3D Models
- Digital Assets
- x402
- Agentic Payments
- MCP
- Architecture
- Stablecoins
---
