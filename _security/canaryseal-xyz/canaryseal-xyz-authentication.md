---
anonymous_access: false
api_key_in: []
api_specs:
- filename: canaryseal-xyz-security-api-openapi.yml
  format: yaml
  label: CanarySeal Security API
  slug: canaryseal-xyz-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canaryseal-xyz/openapi/canaryseal-xyz-security-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: CanarySeal Authentication
name_suffix: Authentication
oauth_flows: []
overview: CanarySeal secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CanarySeal
provider_slug: canaryseal-xyz
scheme_count: 1
schemes:
- description: Solana Mainnet USDC x402 v2 payment flow. Unpaid calls return HTTP 402 with Base64 PAYMENT-REQUIRED challenge; retry with signed PAYMENT-SIGNATURE header (or legacy X-PAYMENT). Invalid paid requests return 400 before settlement (zero charge).
  name: x402
  scheme: x402
  sources:
  - openapi/canaryseal-xyz-openapi.yml
  type: http
slug: canaryseal-xyz-authentication
source_filename: canaryseal-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/canaryseal-xyz-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: x402\n  type: http\n  scheme: x402\n  description: Solana Mainnet USDC x402 v2 payment flow. Unpaid calls return HTTP 402 with Base64\n    PAYMENT-REQUIRED challenge; retry with signed PAYMENT-SIGNATURE header (or legacy X-PAYMENT).\n    Invalid paid requests return 400 before settlement (zero charge).\n  sources:\n  - openapi/canaryseal-xyz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/canaryseal-xyz/authentication/canaryseal-xyz-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Security
- AI Agents
- Prompt Injection
- MCP
- x402
- Solana
- Red Teaming
---
