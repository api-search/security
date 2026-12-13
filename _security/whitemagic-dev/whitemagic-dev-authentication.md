---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: whitemagic-dev-aer1-api-openapi.yml
  format: yaml
  label: WhiteMagic Aer1 API
  slug: whitemagic-dev-aer1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-aer1-api-openapi.yml
- filename: whitemagic-dev-anchors-api-openapi.yml
  format: yaml
  label: WhiteMagic Anchors API
  slug: whitemagic-dev-anchors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-anchors-api-openapi.yml
- filename: whitemagic-dev-confinement-api-openapi.yml
  format: yaml
  label: WhiteMagic Confinement API
  slug: whitemagic-dev-confinement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-confinement-api-openapi.yml
- filename: whitemagic-dev-conformance-api-openapi.yml
  format: yaml
  label: WhiteMagic Conformance API
  slug: whitemagic-dev-conformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-conformance-api-openapi.yml
- filename: whitemagic-dev-crystals-api-openapi.yml
  format: yaml
  label: WhiteMagic Crystals API
  slug: whitemagic-dev-crystals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-crystals-api-openapi.yml
- filename: whitemagic-dev-erc8004-api-openapi.yml
  format: yaml
  label: WhiteMagic Erc8004 API
  slug: whitemagic-dev-erc8004-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-erc8004-api-openapi.yml
- filename: whitemagic-dev-health-api-openapi.yml
  format: yaml
  label: WhiteMagic Health API
  slug: whitemagic-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-health-api-openapi.yml
- filename: whitemagic-dev-info-api-openapi.yml
  format: yaml
  label: WhiteMagic Info API
  slug: whitemagic-dev-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-info-api-openapi.yml
- filename: whitemagic-dev-mcp-api-openapi.yml
  format: yaml
  label: WhiteMagic MCP API
  slug: whitemagic-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-mcp-api-openapi.yml
- filename: whitemagic-dev-notarize-api-openapi.yml
  format: yaml
  label: WhiteMagic Notarize API
  slug: whitemagic-dev-notarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-notarize-api-openapi.yml
- filename: whitemagic-dev-receipts-api-openapi.yml
  format: yaml
  label: WhiteMagic Receipts API
  slug: whitemagic-dev-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-receipts-api-openapi.yml
- filename: whitemagic-dev-revocations-api-openapi.yml
  format: yaml
  label: WhiteMagic Revocations API
  slug: whitemagic-dev-revocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-revocations-api-openapi.yml
- filename: whitemagic-dev-verify-anchor-api-openapi.yml
  format: yaml
  label: WhiteMagic Verify Anchor API
  slug: whitemagic-dev-verify-anchor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-verify-anchor-api-openapi.yml
- filename: whitemagic-dev-verify-api-openapi.yml
  format: yaml
  label: WhiteMagic Verify API
  slug: whitemagic-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-verify-api-openapi.yml
- filename: whitemagic-dev-verify-confinement-api-openapi.yml
  format: yaml
  label: WhiteMagic Verify Confinement API
  slug: whitemagic-dev-verify-confinement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-verify-confinement-api-openapi.yml
- filename: whitemagic-dev-verify-receipt-api-openapi.yml
  format: yaml
  label: WhiteMagic Verify Receipt API
  slug: whitemagic-dev-verify-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-verify-receipt-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: derived
name: WhiteMagic Authentication
name_suffix: Authentication
oauth_flows: []
overview: WhiteMagic secures its APIs with apiKey and http across 6 declared security schemes, as derived from its OpenAPI definitions.
provider_name: WhiteMagic
provider_slug: whitemagic-dev
scheme_count: 6
schemes:
- description: 'Evaluation key, invoiced key, or HMAC session pass (Authorization: Bearer <key|wm_pass_...>)'
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/whitemagic-dev-openapi.json
  type: http
- description: Evaluation or invoiced API key (mint free 50/day key at https://mcp.whitemagic.dev/keys)
  in: header
  name: wmKeyHeader
  parameter: X-WM-Key
  sources:
  - openapi/whitemagic-dev-openapi.json
  type: apiKey
- description: HMAC session pass returned after x402 settlement
  in: header
  name: sessionPass
  parameter: X-Session-Pass
  sources:
  - openapi/whitemagic-dev-openapi.json
  type: apiKey
- description: Set to 1 for 10 free evaluation calls/day without an API key
  in: header
  name: trialHeader
  parameter: X-WM-Trial
  sources:
  - openapi/whitemagic-dev-openapi.json
  type: apiKey
- description: x402 v2 payment header (Base mainnet eip155:8453 USDC, scheme exact; $0.002 call pass / $0.01 task lease). HTTP 402 challenge returns PAYMENT-REQUIRED header and JSON accepts array.
  in: header
  name: x402
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/whitemagic-dev-openapi.json
  type: apiKey
- description: x402 v1 legacy payment header fallback (Base USDC)
  in: header
  name: x402Legacy
  parameter: X-PAYMENT
  sources:
  - openapi/whitemagic-dev-openapi.json
  type: apiKey
slug: whitemagic-dev-authentication
source_filename: whitemagic-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/whitemagic-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: 'Evaluation key, invoiced key, or HMAC session pass (Authorization: Bearer <key|wm_pass_...>)'\n  sources:\n  - openapi/whitemagic-dev-openapi.json\n- name: wmKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-WM-Key\n  description: Evaluation or invoiced API key (mint free 50/day key at https://mcp.whitemagic.dev/keys)\n  sources:\n  - openapi/whitemagic-dev-openapi.json\n- name: sessionPass\n  type: apiKey\n  in: header\n  parameter: X-Session-Pass\n  description: HMAC session pass returned after x402 settlement\n  sources:\n  - openapi/whitemagic-dev-openapi.json\n- name: trialHeader\n  type: apiKey\n  in: header\n  parameter: X-WM-Trial\n  description: Set to 1 for 10 free evaluation calls/day without an API key\n  sources:\n  - openapi/whitemagic-dev-openapi.json\n\
  - name: x402\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: x402 v2 payment header (Base mainnet eip155:8453 USDC, scheme exact; $0.002 call\n    pass / $0.01 task lease). HTTP 402 challenge returns PAYMENT-REQUIRED header and JSON accepts\n    array.\n  sources:\n  - openapi/whitemagic-dev-openapi.json\n- name: x402Legacy\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: x402 v1 legacy payment header fallback (Base USDC)\n  sources:\n  - openapi/whitemagic-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/whitemagic-dev/authentication/whitemagic-dev-authentication.yml
summary_line: apiKey/http · 6 schemes
tags:
- Company
- Artificial Intelligence
- Memory
- Local
- Continuity
---
