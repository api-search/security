---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: AegisZero Authentication
name_suffix: Authentication
oauth_flows: []
overview: AegisZero declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AegisZero
provider_slug: aegiszero-io
scheme_count: 1
schemes:
- description: No authentication. Read-only public data.
  evidence: 'Other MCP clients: add a remote server with the same URL. No API key, no headers.'
  type: none
slug: aegiszero-io-authentication
source_filename: aegiszero-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://aegiszero.io/mcp (anonymous initialize + tools/list, HTTP 200, 2026-12-24); https://aegiszero.io/mcp-docs\ndocs: https://aegiszero.io/mcp-docs\nsummary: The MCP server is public and unauthenticated. The docs say \"No API key, no headers\" and instruct Claude users to choose \"No sign-in\"; anonymous initialize and tools/list both returned 200. /.well-known/oauth-protected-resource returned 404.\nschemes:\n- type: none\n  description: No authentication. Read-only public data.\n  evidence: 'Other MCP clients: add a remote server with the same URL. No API key, no headers.'\n"
source_yaml_url: https://artifacts.apis.io/aegiszero-io/authentication/aegiszero-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Prop Trading
- Trading
- Research
- MCP
- Financial Data
- Futures
- Cryptocurrency
- Open Data
---
