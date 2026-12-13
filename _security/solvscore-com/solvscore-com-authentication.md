---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SolvScore Authentication
name_suffix: Authentication
oauth_flows: []
overview: SolvScore secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SolvScore
provider_slug: solvscore-com
scheme_count: 1
schemes:
- description: x402 payment via https://x402-agent-pay.com/facilitator. 0.001 USDC on Base L2.
  in: header
  name: x402
  parameter: X-Payment
  sources:
  - openapi/solvscore-com-openapi.json
  type: apiKey
slug: solvscore-com-authentication
source_filename: solvscore-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/solvscore-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-Payment\n  description: x402 payment via https://x402-agent-pay.com/facilitator. 0.001 USDC on Base L2.\n  sources:\n  - openapi/solvscore-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/solvscore-com/authentication/solvscore-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Credit Scoring
- Blockchain
- Finance
---
