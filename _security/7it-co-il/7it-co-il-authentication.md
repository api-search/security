---
anonymous_access: true
api_key_in: []
api_specs:
- filename: 7it-co-il-7maps-api-openapi.yml
  format: yaml
  label: 7IT Solutions 7 Maps API
  slug: 7it-co-il-7maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7it-co-il/openapi/7it-co-il-7maps-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: 7IT Solutions Authentication
name_suffix: Authentication
oauth_flows: []
overview: 7IT Solutions declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: 7IT Solutions
provider_slug: 7it-co-il
scheme_count: 4
schemes:
- applies_to:
  - route
  - road_conditions
  - watch
  - tool_card
  - preflight
  - verify_lock
  - changes_since
  description: Payment required (x402 v2, PAYMENT-REQUIRED header); USDC on Base (eip155:8453), fixed per-call price in each operation x-payment-info.
  header: PAYMENT-REQUIRED (challenge on 402)
  in: header
  name: x402
  source: https://7it.co.il/openapi.json
  type: payment
- description: x402, USDC on Base, per call; or a 7IT plan license key. Accepted as the license_key argument of the paid 7Maps MCP tools.
  in: argument
  name: 7IT plan license key
  parameter: license_key
  source: https://7it.co.il/.well-known/7maps.json
  type: apiKey
- description: 'Optional: a key from https://7it.co.il/7maps/me/ sent as the X-7Maps-Key header ties calls to your own usage numbers (my_7maps_usage); it changes nothing about what a call costs.'
  header: X-7Maps-Key
  in: header
  name: 7Maps personal key
  required: false
  source: https://7it.co.il/.well-known/7maps.json
  type: apiKey
- description: https://7it.co.il/mcp is public and read-only; initialize and tools/list answered anonymously on 2026-12-23.
  name: none (public MCP)
  source: https://7it.co.il/mcp/server-card
  type: none
slug: 7it-co-il-authentication
source_filename: 7it-co-il-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://7it.co.il/openapi.json\n- https://7it.co.il/.well-known/7maps.json\n- https://7it.co.il/7maps/me/\n- https://7it.co.il/mcp/server-card\nsummary: No sign-in on any public surface. The 7Maps REST operations declare no securitySchemes and are paid per\n  call with x402; the MCP servers are public. A 7IT plan license key can pay instead of x402, and an optional personal\n  key only ties calls to usage numbers.\nschemes:\n- name: x402\n  type: payment\n  in: header\n  header: PAYMENT-REQUIRED (challenge on 402)\n  description: Payment required (x402 v2, PAYMENT-REQUIRED header); USDC on Base (eip155:8453), fixed per-call price\n    in each operation x-payment-info.\n  applies_to:\n  - route\n  - road_conditions\n  - watch\n  - tool_card\n  - preflight\n  - verify_lock\n  - changes_since\n  source: https://7it.co.il/openapi.json\n- name: 7IT plan license key\n  type: apiKey\n  in: argument\n  parameter: license_key\n \
  \ description: x402, USDC on Base, per call; or a 7IT plan license key. Accepted as the license_key argument of\n    the paid 7Maps MCP tools.\n  source: https://7it.co.il/.well-known/7maps.json\n- name: 7Maps personal key\n  type: apiKey\n  in: header\n  header: X-7Maps-Key\n  required: false\n  description: 'Optional: a key from https://7it.co.il/7maps/me/ sent as the X-7Maps-Key header ties calls to your\n    own usage numbers (my_7maps_usage); it changes nothing about what a call costs.'\n  source: https://7it.co.il/.well-known/7maps.json\n- name: none (public MCP)\n  type: none\n  description: https://7it.co.il/mcp is public and read-only; initialize and tools/list answered anonymously on\n    2026-12-23.\n  source: https://7it.co.il/mcp/server-card\n"
source_yaml_url: https://artifacts.apis.io/7it-co-il/authentication/7it-co-il-authentication.yml
summary_line: 4 schemes
tags:
- Company
- MCP
- AI Agents
- A2A
- x402
- Agentic Payments
- Monitoring
- Security
- Developer Tools
- Israel
---
