---
anonymous_access: false
api_key_in: []
api_specs:
- filename: polystrike-xyz-bulk-api-openapi.yml
  format: yaml
  label: Polystrike Bulk API
  slug: polystrike-xyz-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polystrike-xyz/openapi/polystrike-xyz-bulk-api-openapi.yml
- filename: polystrike-xyz-history-api-openapi.yml
  format: yaml
  label: Polystrike History API
  slug: polystrike-xyz-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polystrike-xyz/openapi/polystrike-xyz-history-api-openapi.yml
- filename: polystrike-xyz-metadata-api-openapi.yml
  format: yaml
  label: Polystrike Metadata API
  slug: polystrike-xyz-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polystrike-xyz/openapi/polystrike-xyz-metadata-api-openapi.yml
- filename: polystrike-xyz-performance-api-openapi.yml
  format: yaml
  label: Polystrike Performance API
  slug: polystrike-xyz-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polystrike-xyz/openapi/polystrike-xyz-performance-api-openapi.yml
- filename: polystrike-xyz-predictions-api-openapi.yml
  format: yaml
  label: Polystrike Bucket Prices API
  slug: polystrike-xyz-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polystrike-xyz/openapi/polystrike-xyz-predictions-api-openapi.yml
- filename: polystrike-xyz-system-api-openapi.yml
  format: yaml
  label: Polystrike System API
  slug: polystrike-xyz-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polystrike-xyz/openapi/polystrike-xyz-system-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Polystrike Authentication
name_suffix: Authentication
oauth_flows: []
overview: Polystrike declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Polystrike
provider_slug: polystrike-xyz
scheme_count: 3
schemes:
- description: Data key (ps_pro_ prefix) or trial key.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  type: apiKey
- description: Signed x402 v2 payment for one request, USDC on Base. x402 v1 clients send X-PAYMENT. Requirements arrive in the PAYMENT-REQUIRED header of a 402.
  in: header
  name: X402Auth
  parameter: PAYMENT-SIGNATURE
  type: apiKey
- description: Legacy query parameter accepted on wss://polystrike.xyz/ws; the X-API-Key header is preferred.
  in: query
  name: WebSocketKey
  parameter: api_key
  type: apiKey
slug: polystrike-xyz-authentication
source_filename: polystrike-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://polystrike.xyz/docs/api/overview/\ndocs: https://polystrike.xyz/docs/api/overview/\nsummary: An API key in the X-API-Key header (paid Data key or free trial key), or an x402 payment per request on Base. The public archive, manifest,\n  health and crypto metadata need neither.\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Data key (ps_pro_ prefix) or trial key.\n- name: X402Auth\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: Signed x402 v2 payment for one request, USDC on Base. x402 v1 clients send X-PAYMENT. Requirements arrive in the PAYMENT-REQUIRED\n    header of a 402.\n- name: WebSocketKey\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: Legacy query parameter accepted on wss://polystrike.xyz/ws; the X-API-Key header is preferred.\n"
source_yaml_url: https://artifacts.apis.io/polystrike-xyz/authentication/polystrike-xyz-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Finance
- Data
- Prediction-Market
- Cryptocurrency
- Social Media
- Market Data
---
