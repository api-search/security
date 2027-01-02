---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hoodly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hoodly declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Hoodly
provider_slug: hoodly-io
scheme_count: 3
schemes:
- applies_to: https://gmgn.hoodly.io/mcp
  name: none (Hoodly GMGN Robinhood Research MCP)
  source: https://raw.githubusercontent.com/hoodly-agent/hoodly-gmgn-robinhood-mcp/main/src/index.js
  type: none
- applies_to: pons REST wallet routes
  description: '"Wallet REST routes are DISABLED until this is set. Send: Authorization: Bearer <value>"'
  name: PONS_REST_API_KEY
  scheme: bearer
  type: http
- applies_to: pons MCP HTTP transport
  description: '"Required if PONS_MCP_HOST is ever set to something non-loopback. Send: Authorization: Bearer <value>"'
  name: PONS_MCP_API_KEY
  scheme: bearer
  type: http
slug: hoodly-io-authentication
source_filename: hoodly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://raw.githubusercontent.com/hoodly-agent/mcp-pons/main/.env.example\ndocs: https://github.com/hoodly-agent/mcp-pons/blob/main/docs/SECURITY.md\nnote: No OpenAPI exists. The GMGN research MCP source (src/index.js) declares no client authentication; its only credential\n  is a server-side GMGN_API_KEY kept in the service (\"Keep GMGN_API_KEY only in this service or the Hoodly API secret manager\").\n  The pons server documents bearer tokens for its REST wallet routes and for its HTTP MCP transport when bound off loopback.\nschemes:\n- name: none (Hoodly GMGN Robinhood Research MCP)\n  type: none\n  applies_to: https://gmgn.hoodly.io/mcp\n  source: https://raw.githubusercontent.com/hoodly-agent/hoodly-gmgn-robinhood-mcp/main/src/index.js\n- name: PONS_REST_API_KEY\n  type: http\n  scheme: bearer\n  applies_to: pons REST wallet routes\n  description: '\"Wallet REST routes are DISABLED until this is set. Send: Authorization:\
  \ Bearer <value>\"'\n- name: PONS_MCP_API_KEY\n  type: http\n  scheme: bearer\n  applies_to: pons MCP HTTP transport\n  description: '\"Required if PONS_MCP_HOST is ever set to something non-loopback. Send: Authorization: Bearer <value>\"'\n"
source_yaml_url: https://artifacts.apis.io/hoodly-io/authentication/hoodly-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- AI Agents
- Cryptocurrency
- Robinhood Chain
- Token Research
- Blockchain
---
