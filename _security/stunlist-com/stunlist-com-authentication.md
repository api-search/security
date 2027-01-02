---
anonymous_access: true
api_key_in: []
api_specs:
- filename: stunlist-com-browse-api-openapi.yml
  format: yaml
  label: StunList Browse API
  slug: stunlist-com-browse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-browse-api-openapi.yml
- filename: stunlist-com-checkout-api-openapi.yml
  format: yaml
  label: StunList Checkout API
  slug: stunlist-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-checkout-api-openapi.yml
- filename: stunlist-com-referrals-api-openapi.yml
  format: yaml
  label: StunList Referrals API
  slug: stunlist-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-referrals-api-openapi.yml
- filename: stunlist-com-submit-api-openapi.yml
  format: yaml
  label: StunList Submit API
  slug: stunlist-com-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-submit-api-openapi.yml
- filename: stunlist-com-tools-api-openapi.yml
  format: yaml
  label: StunList Tools API
  slug: stunlist-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-tools-api-openapi.yml
- filename: stunlist-com-x402-api-openapi.yml
  format: yaml
  label: StunList X402 API
  slug: stunlist-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: StunList Authentication
name_suffix: Authentication
oauth_flows: []
overview: StunList declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: StunList
provider_slug: stunlist-com
scheme_count: 2
schemes:
- description: The API at https://stunlist.com and the MCP/A2A endpoint at /mcp are public with no API key and no account.
  name: none
  type: none
- description: Only for the paid /x402/* routes (USDC on Base or Solana, HTTP 402 challenge). The paid MCP tool x402_preflight is paid in-protocol with _meta x402/payment.
  header: PAYMENT-SIGNATURE
  in: header
  name: x402Payment
  type: apiKey
slug: stunlist-com-authentication
source_filename: stunlist-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: StunList authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://stunlist.com/.well-known/agent-card.json\ndocs: https://stunlist.com/agents\nschemes:\n- name: none\n  type: none\n  description: The API at https://stunlist.com and the MCP/A2A endpoint at /mcp are public with no API key and no\n    account.\n- name: x402Payment\n  type: apiKey\n  in: header\n  header: PAYMENT-SIGNATURE\n  description: Only for the paid /x402/* routes (USDC on Base or Solana, HTTP 402 challenge). The paid MCP tool\n    x402_preflight is paid in-protocol with _meta x402/payment.\n"
source_yaml_url: https://artifacts.apis.io/stunlist-com/authentication/stunlist-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Directory
- AI Agents
- Agent Readiness
- MCP
- A2A
- x402
- Payments
- Solana
- Website Grading
---
