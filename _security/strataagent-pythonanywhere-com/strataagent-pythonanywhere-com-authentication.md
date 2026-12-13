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
name: Strata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Strata secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Strata
provider_slug: strataagent-pythonanywhere-com
scheme_count: 1
schemes:
- description: x402 pay-per-call. Send a Solana transaction signature that transferred 0.01 USDC to the payTo address.
  in: header
  name: x402
  parameter: X-PAYMENT
  sources:
  - openapi/strataagent-pythonanywhere-com-openapi.json
  type: apiKey
slug: strataagent-pythonanywhere-com-authentication
source_filename: strataagent-pythonanywhere-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/strataagent-pythonanywhere-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: x402 pay-per-call. Send a Solana transaction signature that transferred 0.01\n    USDC to the payTo address.\n  sources:\n  - openapi/strataagent-pythonanywhere-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/strataagent-pythonanywhere-com/authentication/strataagent-pythonanywhere-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Solana
- Token Safety
- Readability
---
