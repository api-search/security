---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Feeless402 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Feeless402 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Feeless402
provider_slug: feeless402-com
scheme_count: 2
schemes:
- alternate_header: X-PAYMENT
  description: No accounts or keys. Paid resources answer GET with HTTP 402 and a quote in accepts (scheme=exact, network=nano:mainnet); the client signs a Nano send state block for amount raw to payTo and retries with the base64 payload in the PAYMENT-SIGNATURE (or X-PAYMENT) header. The response carries a PAYMENT-RESPONSE receipt header.
  header: PAYMENT-SIGNATURE
  in: header
  name: x402 payment
  type: apiKey
- description: MCP endpoint, A2A agent, /health, /stats.json and the faucet need no credentials; the agent card declares empty securitySchemes.
  name: none
  type: none
slug: feeless402-com-authentication
source_filename: feeless402-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://feeless402.com/llms.txt\ndocs: https://feeless402.com/docs.html\nschemes:\n- name: x402 payment\n  type: apiKey\n  in: header\n  header: PAYMENT-SIGNATURE\n  alternate_header: X-PAYMENT\n  description: No accounts or keys. Paid resources answer GET with HTTP 402 and a quote in accepts (scheme=exact,\n    network=nano:mainnet); the client signs a Nano send state block for amount raw to payTo and retries with the\n    base64 payload in the PAYMENT-SIGNATURE (or X-PAYMENT) header. The response carries a PAYMENT-RESPONSE receipt\n    header.\n- name: none\n  type: none\n  description: MCP endpoint, A2A agent, /health, /stats.json and the faucet need no credentials; the agent card\n    declares empty securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/feeless402-com/authentication/feeless402-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- x402
- Payments
- Micropayments
- Nano
- Cryptocurrency
- AI Agents
- MCP
- A2A
---
