---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Followin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Followin declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Followin
provider_slug: followin-io
scheme_count: 1
schemes:
- applies_to:
  - https://mcp.followin.io/v2/mcp
  - https://mcp.followin.io/v2/sse
  description: Followin API key, issued on signup at https://followin.io/mcp (free tier, no credit card).
  evidence: https://registry.modelcontextprotocol.io/v0/servers?search=followin
  in: header
  name: x-api-key
  parameter: x-api-key
  required: true
  secret: true
  type: apiKey
slug: followin-io-authentication
source_filename: followin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Followin authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://registry.modelcontextprotocol.io/v0/servers?search=followin\nnote: Followin publishes no OpenAPI, so there are no securitySchemes to derive. This profile comes from the remotes[].headers block of the official MCP registry entry io.followin/market-data (version 2.0.0). followin.io/mcp answered our probes with a Vercel bot challenge (HTTP 429), so we could not read the provider's own docs page.\nschemes:\n- name: x-api-key\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  required: true\n  secret: true\n  description: \"Followin API key, issued on signup at https://followin.io/mcp (free tier, no credit card).\"\n  applies_to:\n  - https://mcp.followin.io/v2/mcp\n  - https://mcp.followin.io/v2/sse\n  evidence: https://registry.modelcontextprotocol.io/v0/servers?search=followin\nsignup: https://followin.io/mcp\nobserved:\n- url: https://mcp.followin.io/v2/mcp\n  status: 401\n  note:\
  \ Anonymous MCP initialize returned 401. This was recorded by the identity pass in apis.yml x-coverage.\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/followin-io/authentication/followin-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Market Data
- News
- MCP
- US Equities
- Financial Research
---
