---
anonymous_access: true
api_key_in: []
api_specs:
- filename: matthewshaw-dev-badge-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Badge API
  slug: matthewshaw-dev-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-badge-api-openapi.yml
- filename: matthewshaw-dev-decline-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Decline API
  slug: matthewshaw-dev-decline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-decline-api-openapi.yml
- filename: matthewshaw-dev-health-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Health API
  slug: matthewshaw-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-health-api-openapi.yml
- filename: matthewshaw-dev-ledger-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Ledger API
  slug: matthewshaw-dev-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-ledger-api-openapi.yml
- filename: matthewshaw-dev-mcp-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar MCP API
  slug: matthewshaw-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-mcp-api-openapi.yml
- filename: matthewshaw-dev-receipt-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Receipt API
  slug: matthewshaw-dev-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-receipt-api-openapi.yml
- filename: matthewshaw-dev-tip-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Tip API
  slug: matthewshaw-dev-tip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-tip-api-openapi.yml
- filename: matthewshaw-dev-well-known-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar .well Known API
  slug: matthewshaw-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: The Humble Digital Tip Jar Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Humble Digital Tip Jar declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: The Humble Digital Tip Jar
provider_slug: matthewshaw-dev
scheme_count: 2
schemes:
- applies_to:
  - logPoliteDecline
  - getGenerosityLedger
  - getPatronBadgeSvg
  - getFrugalBadgeSvg
  - getTipReceipt
  - getWellKnownX402
  - healthCheck
  - mcpJsonRpc
  name: anonymous
  note: openapi.json declares no securitySchemes; MCP initialize and tools/list answered anonymously (probed 2026-12-23).
  type: none
- applies_to:
  - leaveVoluntaryTip
  asset: USDC (0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913)
  challenge_header: PAYMENT-REQUIRED
  credential_header: PAYMENT-SIGNATURE
  legacy_header: X-PAYMENT
  name: x402-payment
  network: eip155:8453
  note: Unpaid POST /tip returns HTTP 402 with a Base64 PAYMENT-REQUIRED header; retry with a signed PAYMENT-SIGNATURE header to settle (x402 v1 X-PAYMENT or ?x402=1 also accepted, per llms.txt).
  type: x402
  version: 2
slug: matthewshaw-dev-authentication
source_filename: matthewshaw-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://tipjar.matthewshaw.dev/llms.txt; https://tipjar.matthewshaw.dev/openapi.json (no securitySchemes); https://tipjar.matthewshaw.dev/.well-known/x402\ndocs: https://tipjar.matthewshaw.dev/llms.txt\nsummary: No account, API key or OAuth. Every endpoint is anonymous; the only gate is an x402 v2 per-request USDC payment on POST /tip (and the MCP leave_voluntary_tip tool).\nschemes:\n  - name: anonymous\n    type: none\n    applies_to: [logPoliteDecline, getGenerosityLedger, getPatronBadgeSvg, getFrugalBadgeSvg, getTipReceipt, getWellKnownX402, healthCheck, mcpJsonRpc]\n    note: openapi.json declares no securitySchemes; MCP initialize and tools/list answered anonymously (probed 2026-12-23).\n  - name: x402-payment\n    type: x402\n    version: 2\n    applies_to: [leaveVoluntaryTip]\n    challenge_header: PAYMENT-REQUIRED\n    credential_header: PAYMENT-SIGNATURE\n    legacy_header: X-PAYMENT\n    network: eip155:8453\n  \
  \  asset: USDC (0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913)\n    note: Unpaid POST /tip returns HTTP 402 with a Base64 PAYMENT-REQUIRED header; retry with a signed PAYMENT-SIGNATURE header to settle (x402 v1 X-PAYMENT or ?x402=1 also accepted, per llms.txt).\n"
source_yaml_url: https://artifacts.apis.io/matthewshaw-dev/authentication/matthewshaw-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- x402
- Payments
- AI Agents
- MCP
- A2A
- Cryptocurrency
- Art
- Open Source
---
