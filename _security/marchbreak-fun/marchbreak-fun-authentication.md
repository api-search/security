---
anonymous_access: true
api_key_in: []
api_specs:
- filename: marchbreak-fun-x402-api-openapi.yml
  format: yaml
  label: March Break Forensic Evidence Archive X402 API
  slug: marchbreak-fun-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marchbreak-fun/openapi/marchbreak-fun-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: March Break Forensic Evidence Archive Authentication
name_suffix: Authentication
oauth_flows: []
overview: March Break Forensic Evidence Archive declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: March Break Forensic Evidence Archive
provider_slug: marchbreak-fun
scheme_count: 2
schemes:
- description: No credentials or accounts. The metered POST /api/x402/evidence-query (and MCP marchbreak_evidence_query) answers HTTP 402 with a PAYMENT-REQUIRED header until a payment is presented; settlement in USDC (and other listed assets) on Solana, Base (eip155:8453) or X Layer (eip155:196) via the PayAI facilitator. The MCP tool description also mentions "a verified external receipt or prepaid key"; the CORS headers list X-Holosol-Session and X-Holosol-Fleet-Token.
  evidence: https://marchbreak.fun/.well-known/x402.json
  name: x402 v2 payment
  type: x402
- description: Static evidence downloads, the free MCP tools, the A2A agent card and discovery documents require no authentication.
  name: anonymous
  type: none
slug: marchbreak-fun-authentication
source_filename: marchbreak-fun-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://marchbreak.fun/.well-known/x402.json; https://marchbreak.fun/openapi.json\ndocs: https://marchbreak.fun/.well-known/x402.json\nschemes:\n- type: x402\n  name: x402 v2 payment\n  description: No credentials or accounts. The metered POST /api/x402/evidence-query (and MCP marchbreak_evidence_query) answers HTTP 402 with a PAYMENT-REQUIRED header until a payment is presented; settlement in USDC (and other listed assets) on Solana, Base (eip155:8453) or X Layer (eip155:196) via the PayAI facilitator. The MCP tool description also mentions \"a verified external receipt or prepaid key\"; the CORS headers list X-Holosol-Session and X-Holosol-Fleet-Token.\n  evidence: https://marchbreak.fun/.well-known/x402.json\n- type: none\n  name: anonymous\n  description: Static evidence downloads, the free MCP tools, the A2A agent card and discovery documents require no authentication.\nnote: openapi.json declares no securitySchemes; the\
  \ payment requirement is expressed as x-payment-info (protocols [x402], priceUsd 0.001) and a 402 response.\n"
source_yaml_url: https://artifacts.apis.io/marchbreak-fun/authentication/marchbreak-fun-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Solana
- Blockchain
- Forensics
- Research Data
- x402
- MCP
- A2A
- Datasets
---
