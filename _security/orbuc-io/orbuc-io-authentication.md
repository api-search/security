---
anonymous_access: true
api_key_in: []
api_specs:
- filename: orbuc-io-openapi-generated.yml
  format: yaml
  label: Orbuc Data API
  slug: orbuc-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbuc-io/openapi/_ae-authored/orbuc-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Orbuc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orbuc declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Orbuc
provider_slug: orbuc-io
scheme_count: 3
schemes:
- applies_to: https://mcp.orbuc.io/mcp/orbuc
  name: none (MCP)
  type: none
- applies_to: https://mcp.orbuc.io/x402/*
  challenge: HTTP 402 with accepts[] (scheme exact; Base eip155 and Solana networks; USDC)
  facilitator: https://api.cdp.coinbase.com/platform/v2/x402
  header: PAYMENT-SIGNATURE
  name: x402 payment
  type: x402
- applies_to: https://mcp.orbuc.io/mcp/orbuc/v1/* and /mcp/orbuc/api/v1/*
  header: x-api-key
  in: header
  name: API key
  onboarding: Contact hello@orbuc.io
  type: apiKey
slug: orbuc-io-authentication
source_filename: orbuc-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://orbuc.io/x402\ndocs: https://orbuc.io/x402\nsummary: 'Three access paths: the MCP server needs no authentication; x402 routes authenticate each request by on-chain USDC payment proven in a PAYMENT-SIGNATURE header; subscription REST routes use an x-api-key header issued on request.'\nschemes:\n- name: none (MCP)\n  type: none\n  applies_to: https://mcp.orbuc.io/mcp/orbuc\n- name: x402 payment\n  type: x402\n  header: PAYMENT-SIGNATURE\n  challenge: HTTP 402 with accepts[] (scheme exact; Base eip155 and Solana networks; USDC)\n  facilitator: https://api.cdp.coinbase.com/platform/v2/x402\n  applies_to: https://mcp.orbuc.io/x402/*\n- name: API key\n  type: apiKey\n  in: header\n  header: x-api-key\n  applies_to: https://mcp.orbuc.io/mcp/orbuc/v1/* and /mcp/orbuc/api/v1/*\n  onboarding: Contact hello@orbuc.io\n"
source_yaml_url: https://artifacts.apis.io/orbuc-io/authentication/orbuc-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- Stablecoins
- Bitcoin
- Market Data
- MCP
- x402
- On-Chain Data
- Digital Assets
---
