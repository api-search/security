---
anonymous_access: true
api_key_in: []
api_specs:
- filename: bridgecrypto-io-public-api-openapi.yml
  format: yaml
  label: Bridge Crypto Public API
  slug: bridgecrypto-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgecrypto-io/openapi/bridgecrypto-io-public-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Bridge Crypto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bridge Crypto declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Bridge Crypto
provider_slug: bridgecrypto-io
scheme_count: 2
schemes:
- applies_to: Public REST API (GET /api/v1/config, GET /api/v1/quote, GET /healthz)
  evidence: 'llms.txt: "It is read-only and needs no authentication."'
  name: none
  type: none
- applies_to: MCP server https://bridgecrypto.io/mcp and the web app
  description: 'login_start returns a one-time message signed with the agent wallet: EIP-191 for EVM, Ed25519 over the raw UTF-8 message for Solana (hex signature), or TIP-191 V2 for Tron; login_finish binds the wallet to the MCP session. The resulting API bearer token is held server-side keyed by Mcp-Session-Id and never returned to the model.'
  name: wallet-signature
  type: custom
slug: bridgecrypto-io-authentication
source_filename: bridgecrypto-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Bridge Crypto authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://bridgecrypto.io/ai-agents/\ndocs: https://bridgecrypto.io/ai-agents/\nschemes:\n- name: none\n  type: none\n  applies_to: Public REST API (GET /api/v1/config, GET /api/v1/quote, GET /healthz)\n  evidence: 'llms.txt: \"It is read-only and needs no authentication.\"'\n- name: wallet-signature\n  type: custom\n  applies_to: MCP server https://bridgecrypto.io/mcp and the web app\n  description: 'login_start returns a one-time message signed with the agent wallet: EIP-191 for EVM, Ed25519 over\n    the raw UTF-8 message for Solana (hex signature), or TIP-191 V2 for Tron; login_finish binds the wallet to the\n    MCP session. The resulting API bearer token is held server-side keyed by Mcp-Session-Id and never returned to\n    the model.'\nopenapi_security_schemes: []\nnote: The OpenAPI declares no securitySchemes, consistent with a read-only public surface.\n"
source_yaml_url: https://artifacts.apis.io/bridgecrypto-io/authentication/bridgecrypto-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cryptocurrency
- Stablecoins
- Bridge
- USDC
- USDT
- Blockchain
- MCP
- Payments
---
