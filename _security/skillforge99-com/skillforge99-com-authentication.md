---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Skillforge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skillforge declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Skillforge
provider_slug: skillforge99-com
scheme_count: 2
schemes:
- description: 'Every render endpoint takes Authorization: Bearer <your key>. Keys are prefixed sfr_, created with POST /v1/keys (no signup, no card), shown once, and are the only credential the API uses; there is no separate account or password. The same header authenticates the MCP endpoint https://render.skillforge99.com/mcp.'
  key_prefix: sfr_
  name: bearerApiKey
  scheme: bearer
  type: http
- description: Agent buyers can pay per call in USDC via x402 (https://x402.org), no account or API key needed, settled on Base through Coinbase's facilitator.
  name: x402
  type: payment
slug: skillforge99-com-authentication
source_filename: skillforge99-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skillforge99.com/render/\ndocs: https://skillforge99.com/render/\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  description: 'Every render endpoint takes Authorization: Bearer <your key>. Keys are prefixed sfr_, created with POST /v1/keys (no signup, no card), shown once, and are the only credential the API uses; there is no separate account or password. The same header authenticates the MCP endpoint https://render.skillforge99.com/mcp.'\n  key_prefix: sfr_\n- name: x402\n  type: payment\n  description: Agent buyers can pay per call in USDC via x402 (https://x402.org), no account or API key needed, settled on Base through Coinbase's facilitator.\n"
source_yaml_url: https://artifacts.apis.io/skillforge99-com/authentication/skillforge99-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Tools
- Claude Code
- MCP
- Screenshots
- PDF Generation
- Open Graph Images
- Web Extraction
- x402
---
