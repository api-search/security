---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OrbitWan Authentication
name_suffix: Authentication
oauth_flows: []
overview: OrbitWan declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: OrbitWan
provider_slug: orbitwan-io
scheme_count: 3
schemes:
- applies_to: MCP server (free tools)
  description: The server needs no key.
  docs: https://docs.orbitwan.io/developers/mcp-server/
  name: none
  type: none
- applies_to: premium web routes and orbitpay_* MCP tools
  docs: https://docs.orbitwan.io/developers/orbitpay/
  freshness_seconds: 30
  headers:
  - X-Payer
  - X-Timestamp
  - X-Signature
  in: header
  name: orbitpay-prepaid-signature
  signature: EIP-191 personal_sign of the message "orbitwan-api <unix_seconds>"
  type: apiKey
- applies_to: the four premium web routes
  description: Pay per request in USDC on Base with a standard x402 client such as x402-fetch or @x402/fetch; unpaid calls answer HTTP 402 with payment requirements.
  docs: https://docs.orbitwan.io/developers/orbitpay/
  manifest: https://orbitwan.io/.well-known/x402
  name: x402
  type: x402
slug: orbitwan-io-authentication
source_filename: orbitwan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.orbitwan.io/developers/orbitpay/\n- https://docs.orbitwan.io/developers/mcp-server/\n- https://orbitwan.io/.well-known/x402\ndocs: https://docs.orbitwan.io/developers/orbitpay/\nsummary: No accounts, API keys or OAuth. The MCP server and its free tools need no authentication. The four premium datasets (web routes under orbitwan.io/idx and the matching orbitpay_* MCP tools) are paid either per request with x402 (USDC on Base, exact scheme, settled by orbitwan.io) or from prepaid credit, where the paying wallet signs \"orbitwan-api <unix_seconds>\" with EIP-191 and sends X-Payer, X-Timestamp and X-Signature; the timestamp must be within 30 seconds.\nschemes:\n- name: none\n  type: none\n  applies_to: MCP server (free tools)\n  description: The server needs no key.\n  docs: https://docs.orbitwan.io/developers/mcp-server/\n- name: orbitpay-prepaid-signature\n  type: apiKey\n  in: header\n  headers:\n  - X-Payer\n\
  \  - X-Timestamp\n  - X-Signature\n  signature: EIP-191 personal_sign of the message \"orbitwan-api <unix_seconds>\"\n  freshness_seconds: 30\n  applies_to: premium web routes and orbitpay_* MCP tools\n  docs: https://docs.orbitwan.io/developers/orbitpay/\n- name: x402\n  type: x402\n  applies_to: the four premium web routes\n  description: Pay per request in USDC on Base with a standard x402 client such as x402-fetch or @x402/fetch; unpaid calls answer HTTP 402 with payment requirements.\n  manifest: https://orbitwan.io/.well-known/x402\n  docs: https://docs.orbitwan.io/developers/orbitpay/\n"
source_yaml_url: https://artifacts.apis.io/orbitwan-io/authentication/orbitwan-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Blockchain
- Wanchain
- Block Explorer
- Cross-Chain
- MCP
- x402
- Web3
- Cryptocurrency
---
