---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Second Eyes Authentication
name_suffix: Authentication
oauth_flows: []
overview: Second Eyes secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Second Eyes
provider_slug: secondeyesai-com
scheme_count: 1
schemes:
- description: x402 v2 payment. First call returns 402 with a PAYMENT-REQUIRED header carrying accepts[]. Sign USDC on Base (eip155:8453) via ExactEvmScheme and retry with the PAYMENT-SIGNATURE header.
  name: x402Payment
  scheme: payment
  sources:
  - openapi/secondeyesai-com-openapi.json
  type: http
slug: secondeyesai-com-authentication
source_filename: secondeyesai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/secondeyesai-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: x402Payment\n  type: http\n  scheme: payment\n  description: x402 v2 payment. First call returns 402 with a PAYMENT-REQUIRED header carrying\n    accepts[]. Sign USDC on Base (eip155:8453) via ExactEvmScheme and retry with the PAYMENT-SIGNATURE\n    header.\n  sources:\n  - openapi/secondeyesai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/secondeyesai-com/authentication/secondeyesai-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Verification
- Payments
- MCP
- Autonomous Agents
- x402
- Base-Network
---
