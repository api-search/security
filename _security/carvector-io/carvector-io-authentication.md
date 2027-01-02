---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: carvector-io-dtc-api-openapi.yml
  format: yaml
  label: CarVector.io DTC API
  slug: carvector-io-dtc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-dtc-api-openapi.yml
- filename: carvector-io-meta-api-openapi.yml
  format: yaml
  label: CarVector.io Meta API
  slug: carvector-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-meta-api-openapi.yml
- filename: carvector-io-safety-api-openapi.yml
  format: yaml
  label: CarVector.io Safety API
  slug: carvector-io-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-safety-api-openapi.yml
- filename: carvector-io-vehicles-api-openapi.yml
  format: yaml
  label: CarVector.io Vehicles API
  slug: carvector-io-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-vehicles-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CarVector.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: CarVector.io secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CarVector.io
provider_slug: carvector-io
scheme_count: 3
schemes:
- description: 'Your CarVector key: `Authorization: Bearer cv_…`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/carvector-io-openapi.yml
  - https://carvector.io/docs/authentication
  type: http
- description: 'Your CarVector key: `X-API-Key: cv_…` (for gateways that reserve `Authorization`).'
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/carvector-io-openapi.yml
  type: apiKey
- description: Keyless pay-per-call. "Send no key and the API answers 402 with x402 terms; pay them and the same request returns data." Settlement is USDC on Base at $0.01 per call; x402 requests are served at free-tier limits and endpoints requiring a paid plan cannot be unlocked this way.
  name: x402
  sources:
  - https://carvector.io/docs/authentication
  type: payment
slug: carvector-io-authentication
source_filename: carvector-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://carvector.io/docs/authentication\ndocs: https://carvector.io/docs/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  key_prefix: cv_\n  unauthenticated_operations:\n  - getStatus\n  - getOpenApi\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your CarVector key: `Authorization: Bearer cv_…`.'\n  sources:\n  - openapi/carvector-io-openapi.yml\n  - https://carvector.io/docs/authentication\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Your CarVector key: `X-API-Key: cv_…` (for gateways that reserve `Authorization`).'\n  sources:\n  - openapi/carvector-io-openapi.yml\n- name: x402\n  type: payment\n  description: Keyless pay-per-call. \"Send no key and the API answers 402 with x402 terms; pay them and the same request returns data.\" Settlement is USDC on Base at $0.01 per call; x402 requests are served at free-tier\
  \ limits and endpoints requiring a paid plan cannot be unlocked this way.\n  sources:\n  - https://carvector.io/docs/authentication\nkey_management:\n  issuance: Create a key from your dashboard. Keys are prefixed with cv_ and shown in full only once, at creation — we store a hash, never the raw key.\n  multiple_keys: You can create multiple keys (e.g. one per environment) and give each a label.\n  revocation: Revocation takes effect on the next request — a revoked key returns 401.\n  guidance: Never embed it in client-side code, a mobile app, or a public repo.\nerrors:\n  bad_key: 401 invalid_api_key\n  no_key: 402 payment_required (x402 terms)\n"
source_yaml_url: https://artifacts.apis.io/carvector-io/authentication/carvector-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Automotive
- Vehicle Data
- Vehicle Recalls
- Diagnostic Trouble Codes
- MCP
- Fleet Management
---
