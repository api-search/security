---
anonymous_access: true
api_key_in: []
api_specs:
- filename: segmara-com-public-api-openapi.yml
  format: yaml
  label: Segmara Public API
  slug: segmara-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segmara-com/openapi/segmara-com-public-api-openapi.yml
- filename: segmara-com-x402-api-openapi.yml
  format: yaml
  label: Segmara X402 API
  slug: segmara-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segmara-com/openapi/segmara-com-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Segmara Authentication
name_suffix: Authentication
oauth_flows: []
overview: Segmara declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Segmara
provider_slug: segmara-com
scheme_count: 4
schemes:
- description: Free routes (ticker lookup, health, catalog, /api/public/*.json feeds) and 20 hosted MCP calls/day per IP need no credentials.
  name: none
  type: none
- description: 'Authorization: Bearer <key> -- free sandbox key (sgf_, 50 calls/day), 30-day pass key (1,000 calls/day) or subscription key.'
  header: Authorization
  in: header
  key_prefixes:
  - sgf_
  name: bearer_key
  scheme: bearer
  type: http
- description: x402 v2 pay-per-call, Base or Solana USDC; discovery at https://segmara.com/.well-known/x402.
  header: PAYMENT-SIGNATURE
  name: x402
  type: payment
- description: Machine Payments Protocol on Tempo mainnet USDC.e.
  header: 'WWW-Authenticate: Payment'
  name: mpp
  type: payment
slug: segmara-com-authentication
source_filename: segmara-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://segmara.com/edgar-venture-index/api/ ; https://segmara.com/.well-known/mcp.json ; https://segmara.com/.well-known/oauth-protected-resource\ndocs: https://segmara.com/edgar-venture-index/api/\nsummary: 'The published OpenAPI declares no securitySchemes. The docs describe four access modes: anonymous (free routes, public JSON feeds, 20 MCP calls/day per IP), a free sandbox Bearer key (sgf_ prefix, minted by POST /api/x402/free-key), a paid pass/subscription Bearer key, and per-call x402 v2 (PAYMENT-SIGNATURE, Base/Solana USDC) or MPP (WWW-Authenticate: Payment, Tempo USDC.e) payment.'\nschemes:\n- name: none\n  type: none\n  description: Free routes (ticker lookup, health, catalog, /api/public/*.json feeds) and 20 hosted MCP calls/day per IP need no credentials.\n- name: bearer_key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefixes:\n  - sgf_\n  description: 'Authorization: Bearer <key>\
  \ -- free sandbox key (sgf_, 50 calls/day), 30-day pass key (1,000 calls/day) or subscription key.'\n- name: x402\n  type: payment\n  header: PAYMENT-SIGNATURE\n  description: x402 v2 pay-per-call, Base or Solana USDC; discovery at https://segmara.com/.well-known/x402.\n- name: mpp\n  type: payment\n  header: 'WWW-Authenticate: Payment'\n  description: Machine Payments Protocol on Tempo mainnet USDC.e.\noauth_protected_resource:\n  url: https://segmara.com/.well-known/oauth-protected-resource\n  scopes_supported:\n  - sec:read\n  - ipo:read\n  - mcp:tools\n  note: Document is served for the MCP resource but names no authorization_servers and /.well-known/oauth-authorization-server returns 404.\n"
source_yaml_url: https://artifacts.apis.io/segmara-com/authentication/segmara-com-authentication.yml
summary_line: 4 schemes
tags:
- Company
- SEC EDGAR
- Financial Data
- Insider Trading
- IPOs
- MCP
- x402
- Investment Research
---
