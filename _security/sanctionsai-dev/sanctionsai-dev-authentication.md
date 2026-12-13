---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sanctionsai-dev-dashboard-api-openapi.yml
  format: yaml
  label: Sanctions AI Dashboard API
  slug: sanctionsai-dev-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-dashboard-api-openapi.yml
- filename: sanctionsai-dev-health-api-openapi.yml
  format: yaml
  label: Sanctions AI Health API
  slug: sanctionsai-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-health-api-openapi.yml
- filename: sanctionsai-dev-kya-api-openapi.yml
  format: yaml
  label: Sanctions AI Kya API
  slug: sanctionsai-dev-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-kya-api-openapi.yml
- filename: sanctionsai-dev-risk-api-openapi.yml
  format: yaml
  label: Sanctions AI Risk API
  slug: sanctionsai-dev-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-risk-api-openapi.yml
- filename: sanctionsai-dev-sanctions-api-openapi.yml
  format: yaml
  label: Sanctions AI Sanctions API
  slug: sanctionsai-dev-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-sanctions-api-openapi.yml
- filename: sanctionsai-dev-x402-api-openapi.yml
  format: yaml
  label: Sanctions AI X402 API
  slug: sanctionsai-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionsai-dev/openapi/sanctionsai-dev-x402-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Sanctions AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sanctions AI secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Sanctions AI
provider_slug: sanctionsai-dev
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/sanctionsai-dev-openapi.json
  type: apiKey
- description: Base64-encoded x402 v2 PaymentPayload ($0.05 USDC/check)
  in: header
  name: x402
  parameter: Payment-Signature
  sources:
  - openapi/sanctionsai-dev-openapi.json
  type: apiKey
slug: sanctionsai-dev-authentication
source_filename: sanctionsai-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/sanctionsai-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/sanctionsai-dev-openapi.json\n- name: x402\n  type: apiKey\n  in: header\n  parameter: Payment-Signature\n  description: Base64-encoded x402 v2 PaymentPayload ($0.05 USDC/check)\n  sources:\n  - openapi/sanctionsai-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sanctionsai-dev/authentication/sanctionsai-dev-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Artificial Intelligence
- Payments
- Compliance
- OFAC
- Screening
---
