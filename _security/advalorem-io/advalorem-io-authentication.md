---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: advalorem-io-capabilities-api-openapi.yml
  format: yaml
  label: Ad Valorem Capabilities API
  slug: advalorem-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-capabilities-api-openapi.yml
- filename: advalorem-io-discovery-api-openapi.yml
  format: yaml
  label: Ad Valorem Discovery API
  slug: advalorem-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-discovery-api-openapi.yml
- filename: advalorem-io-intelligence-api-openapi.yml
  format: yaml
  label: Ad Valorem Intelligence API
  slug: advalorem-io-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-intelligence-api-openapi.yml
- filename: advalorem-io-jobs-api-openapi.yml
  format: yaml
  label: Ad Valorem Jobs API
  slug: advalorem-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-jobs-api-openapi.yml
- filename: advalorem-io-json-rpc-api-openapi.yml
  format: yaml
  label: Ad Valorem JSON RPC API
  slug: advalorem-io-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-json-rpc-api-openapi.yml
- filename: advalorem-io-ops-api-openapi.yml
  format: yaml
  label: Ad Valorem Ops API
  slug: advalorem-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-ops-api-openapi.yml
- filename: advalorem-io-outcomes-api-openapi.yml
  format: yaml
  label: Ad Valorem Outcomes API
  slug: advalorem-io-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-outcomes-api-openapi.yml
- filename: advalorem-io-preview-api-openapi.yml
  format: yaml
  label: Ad Valorem Preview API
  slug: advalorem-io-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-preview-api-openapi.yml
- filename: advalorem-io-providers-api-openapi.yml
  format: yaml
  label: Ad Valorem Providers API
  slug: advalorem-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-providers-api-openapi.yml
- filename: advalorem-io-x402-api-openapi.yml
  format: yaml
  label: Ad Valorem X402 API
  slug: advalorem-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advalorem-io/openapi/advalorem-io-x402-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Ad Valorem Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ad Valorem secures its APIs with apiKey and http across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ad Valorem
provider_slug: advalorem-io
scheme_count: 5
schemes:
- description: API-key Bearer token for `get_status` / `get_receipt` (B-OQ-2 lock). `submit_bundle` uses signature auth in the request body instead — see `AuthEnvelope`.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/advalorem-io-agentnet-execution-api-openapi.yml
  type: http
- description: x402 v2 payment signature header for `submit_bundle`. Absent → 402 with `X402Body` challenge (WP A LOCK v1.1).
  in: header
  name: X402PaymentSignature
  parameter: X-Payment-Signature
  sources:
  - openapi/advalorem-io-agentnet-execution-api-openapi.yml
  type: apiKey
- in: header
  name: x402
  parameter: X-PAYMENT
  sources:
  - openapi/advalorem-io-agentnet-outcomes-api-openapi.yml
  type: apiKey
- description: x402 v1, USDC on Base (eip155:8453); "Send a request without X-PAYMENT to receive a 402 challenge." Not declared as a securityScheme in the MEV Intelligence spec; stated in its operation descriptions.
  in: header
  name: x402 (MEV Intelligence)
  parameter: X-PAYMENT
  sources:
  - https://mev.advalorem.io/openapi.json
  type: apiKey
- description: 'builder_rail https://builder.advalorem.io/rpc: "POST signed bundles only. GET=405, OPTIONS=204, unsigned=401."'
  in: header
  name: Flashbots signature (builder rail)
  parameter: X-Flashbots-Signature
  sources:
  - https://mev.advalorem.io/intelligence
  type: apiKey
slug: advalorem-io-authentication
source_filename: advalorem-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/advalorem-io-agentnet-execution-api-openapi.yml, openapi/advalorem-io-agentnet-outcomes-api-openapi.yml\n- https://mev.advalorem.io/openapi.json\n- https://mev.advalorem.io/intelligence\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: API-key Bearer token for `get_status` / `get_receipt` (B-OQ-2 lock). `submit_bundle` uses signature auth in the request body instead — see `AuthEnvelope`.\n  sources:\n  - openapi/advalorem-io-agentnet-execution-api-openapi.yml\n- name: X402PaymentSignature\n  type: apiKey\n  in: header\n  parameter: X-Payment-Signature\n  description: x402 v2 payment signature header for `submit_bundle`. Absent → 402 with `X402Body` challenge (WP A LOCK v1.1).\n  sources:\n  - openapi/advalorem-io-agentnet-execution-api-openapi.yml\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n \
  \ sources:\n  - openapi/advalorem-io-agentnet-outcomes-api-openapi.yml\n- name: x402 (MEV Intelligence)\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: x402 v1, USDC on Base (eip155:8453); \"Send a request without X-PAYMENT to receive a 402 challenge.\" Not declared as a securityScheme in the MEV Intelligence spec; stated in its operation descriptions.\n  sources:\n  - https://mev.advalorem.io/openapi.json\n- name: Flashbots signature (builder rail)\n  type: apiKey\n  in: header\n  parameter: X-Flashbots-Signature\n  description: 'builder_rail https://builder.advalorem.io/rpc: \"POST signed bundles only. GET=405, OPTIONS=204, unsigned=401.\"'\n  sources:\n  - https://mev.advalorem.io/intelligence\ndocs: https://mev.advalorem.io/intelligence\npartner_auth:\n  path: /orderflow/ingest\n  note: partner-only; external intent sources contact ops@advalorem.io to request a partner JWT\n  source: https://mev.advalorem.io/intelligence\n"
source_yaml_url: https://artifacts.apis.io/advalorem-io/authentication/advalorem-io-authentication.yml
summary_line: apiKey/http · 5 schemes
tags:
- Company
- MEV
- Ethereum
- x402
- MCP
- AI Agents
- Blockchain
- DeFi
- Liquidations
---
