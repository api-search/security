---
anonymous_access: false
api_key_in: []
api_specs:
- filename: obsidianmatrixllc-com-plans-api-openapi.yml
  format: yaml
  label: Obsidian Matrix LLC Plans API
  slug: obsidianmatrixllc-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianmatrixllc-com/openapi/obsidianmatrixllc-com-plans-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Obsidian Matrix LLC Authentication
name_suffix: Authentication
oauth_flows: []
overview: Obsidian Matrix LLC secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Obsidian Matrix LLC
provider_slug: obsidianmatrixllc-com
scheme_count: 1
schemes:
- description: 'x402 payment (v1 and v2). An unpaid call is answered with HTTP 402: the x402 v1 terms (x402Version, accepts[]) in the JSON body and the v2 terms base64-encoded in the PAYMENT-REQUIRED header. Each accepts[] entry is an exact-scheme USDC rail (Base, and Solana when offered). Sign one rail and repeat the same request with the PAYMENT-SIGNATURE header (v2) or the X-PAYMENT header (v1).'
  name: x402
  scheme: x402
  sources:
  - openapi/obsidianmatrixllc-com-openapi.yml
  type: http
slug: obsidianmatrixllc-com-authentication
source_filename: obsidianmatrixllc-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/obsidianmatrixllc-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: x402\n  type: http\n  scheme: x402\n  description: 'x402 payment (v1 and v2). An unpaid call is answered with HTTP 402: the x402\n    v1 terms (x402Version, accepts[]) in the JSON body and the v2 terms base64-encoded in the\n    PAYMENT-REQUIRED header. Each accepts[] entry is an exact-scheme USDC rail (Base, and Solana\n    when offered). Sign one rail and repeat the same request with the PAYMENT-SIGNATURE header\n    (v2) or the X-PAYMENT header (v1).'\n  sources:\n  - openapi/obsidianmatrixllc-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/obsidianmatrixllc-com/authentication/obsidianmatrixllc-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Website Audit
- Contractors
- MCP
- A2A
- x402
- Payments
- SEO
---
