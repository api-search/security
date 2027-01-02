---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spec72-dev-discovery-api-openapi.yml
  format: yaml
  label: Spec72 Discovery API
  slug: spec72-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-discovery-api-openapi.yml
- filename: spec72-dev-orders-api-openapi.yml
  format: yaml
  label: Spec72 Orders API
  slug: spec72-dev-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-orders-api-openapi.yml
- filename: spec72-dev-pay-guard-api-openapi.yml
  format: yaml
  label: Spec72 Pay Guard API
  slug: spec72-dev-pay-guard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-pay-guard-api-openapi.yml
- filename: spec72-dev-receipts-api-openapi.yml
  format: yaml
  label: Spec72 Receipts API
  slug: spec72-dev-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-receipts-api-openapi.yml
- filename: spec72-dev-security-scanners-api-openapi.yml
  format: yaml
  label: Spec72 Security Scanners API
  slug: spec72-dev-security-scanners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spec72-dev/openapi/spec72-dev-security-scanners-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Spec72 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spec72 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Spec72
provider_slug: spec72-dev
scheme_count: 2
schemes:
- description: No account or key. HTTP 402 + PAYMENT-REQUIRED, retry with PAYMENT-SIGNATURE header; USDC on Base, Polygon or Solana (orders also RLUSD/XRP on XRPL).
  name: x402 v2 payment
  type: x402
- description: 'Prepaid credit key (s72_live_...) from redeeming a Gumroad license at spec72.dev/keys; also accepted as Authorization: Bearer. Not usable on Pay Guard, Pay Guard Receipt Verify or Payment Receipt Check.'
  in: header
  name: X-Spec72-Key
  type: apiKey
slug: spec72-dev-authentication
source_filename: spec72-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Spec72 authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://spec72.dev/pricing; https://spec72.dev/llms.txt\ndocs: https://spec72.dev/pricing\nschemes:\n- type: x402\n  name: x402 v2 payment\n  description: No account or key. HTTP 402 + PAYMENT-REQUIRED, retry with PAYMENT-SIGNATURE header; USDC on Base, Polygon or Solana (orders also RLUSD/XRP on XRPL).\n- type: apiKey\n  name: X-Spec72-Key\n  in: header\n  description: 'Prepaid credit key (s72_live_...) from redeeming a Gumroad license at spec72.dev/keys; also accepted as Authorization: Bearer. Not usable on Pay Guard, Pay Guard Receipt Verify or Payment\n    Receipt Check.'\nnote: The OpenAPI declares no securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/spec72-dev/authentication/spec72-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Security
- MCP
- x402
- Payments
- Web3
- Agentic Commerce
---
