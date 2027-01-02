---
anonymous_access: true
api_key_in: []
api_specs:
- filename: ariadnenexus-com-edge-api-openapi.yml
  format: yaml
  label: Ariadne Nexus Inc. Edge API
  slug: ariadnenexus-com-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariadnenexus-com/openapi/ariadnenexus-com-edge-api-openapi.yml
- filename: ariadnenexus-com-mpp-api-openapi.yml
  format: yaml
  label: Ariadne Nexus Inc. Mpp API
  slug: ariadnenexus-com-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariadnenexus-com/openapi/ariadnenexus-com-mpp-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ariadne Nexus Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ariadne Nexus Inc. declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Ariadne Nexus Inc.
provider_slug: ariadnenexus-com
scheme_count: 4
schemes:
- applies_to:
  - computeOpticalConcordanceLtv
  - computeBeneishMScore
  - previewOfacMerkleCommitment
  description: Free Deterministic Edge Calculators (<1ms, No Auth Required), per llms.txt.
  type: none
- description: Stripe Shared Payment Tokens or Tempo USDC.e settlement in answer to a 402 challenge (spec 402 response descriptions).
  header: WWW-Authenticate
  name: MPP (Machine Payments Protocol)
  scheme: Payment
  type: http-402-payment
- description: Base USDC settlement; manifest at https://ariadnenexus.com/.well-known/x402.json.
  facilitator: https://facilitator.x402.org
  header: PAYMENT-REQUIRED
  name: x402 v2
  request_header: X-PAYMENT
  type: http-402-payment
- description: $10/mo MCP Builder Eval Pass ("Get Instant API Key", https://ariadnenexus.com/docs/mcp) and Stripe Projects provisioning (stripe provision ariadnenexus). Header name not documented.
  name: Builder Pass / provisioned agent key
  type: apiKey
slug: ariadnenexus-com-authentication
source_filename: ariadnenexus-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Ariadne Nexus authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://ariadnenexus.com/llms.txt\n- https://ariadnenexus.com/SKILL.md\n- https://ariadnenexus.com/openapi.json\ndocs: https://ariadnenexus.com/llms.txt\nsummary: >-\n  The OpenAPI declares no securitySchemes. Free edge calculators and the MCP tools/list are anonymous.\n  Paid routes use HTTP 402 payment challenges instead of API keys (\"Pay per call without API keys\",\n  SKILL.md); subscription access is via a Builder Pass key or RapidAPI Pro.\nschemes:\n- type: none\n  applies_to: [computeOpticalConcordanceLtv, computeBeneishMScore, previewOfacMerkleCommitment]\n  description: Free Deterministic Edge Calculators (<1ms, No Auth Required), per llms.txt.\n- type: http-402-payment\n  name: MPP (Machine Payments Protocol)\n  header: WWW-Authenticate\n  scheme: Payment\n  description: Stripe Shared Payment Tokens or Tempo USDC.e settlement in answer to a 402 challenge (spec 402 response descriptions).\n\
  - type: http-402-payment\n  name: x402 v2\n  header: PAYMENT-REQUIRED\n  request_header: X-PAYMENT\n  facilitator: https://facilitator.x402.org\n  description: Base USDC settlement; manifest at https://ariadnenexus.com/.well-known/x402.json.\n- type: apiKey\n  name: Builder Pass / provisioned agent key\n  description: >-\n    $10/mo MCP Builder Eval Pass (\"Get Instant API Key\", https://ariadnenexus.com/docs/mcp) and Stripe\n    Projects provisioning (stripe provision ariadnenexus). Header name not documented.\n"
source_yaml_url: https://artifacts.apis.io/ariadnenexus-com/authentication/ariadnenexus-com-authentication.yml
summary_line: 4 schemes
tags:
- Quantitative Finance
- Sanctions Screening
- OFAC
- SEC Forensics
- Fixed Income
- Art Lending
- Securities Litigation
- MCP
- x402
- Machine Payments
---
