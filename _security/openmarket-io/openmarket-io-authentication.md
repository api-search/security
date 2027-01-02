---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Openmarket Authentication
name_suffix: Authentication
oauth_flows: []
overview: Openmarket declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Openmarket
provider_slug: openmarket-io
scheme_count: 1
schemes:
- applies_to: https://mcp.openmarket.io/mcp
  description: 'Transport: Streamable HTTP. No authentication. Free, shared capacity limits.'
  name: none
  type: none
  verified: initialize and tools/list answered HTTP 200 anonymously on 2026-12-25
slug: openmarket-io-authentication
source_filename: openmarket-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://openmarket.io/docs.md\ndocs: https://openmarket.io/docs\nschemes:\n- name: none\n  type: none\n  applies_to: https://mcp.openmarket.io/mcp\n  description: 'Transport: Streamable HTTP. No authentication. Free, shared capacity limits.'\n  verified: initialize and tools/list answered HTTP 200 anonymously on 2026-12-25\nsummary: The Openmarket MCP server is public and unauthenticated; no API key, OAuth or Facebook login is used. Callers\n  are distinguished for rate allowance by client-supplied identifiers where available (see privacy#mcp).\n"
source_yaml_url: https://artifacts.apis.io/openmarket-io/authentication/openmarket-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Marketplace
- Shopping
- Search
- Local Listings
- Facebook Marketplace
- AI Agents
---
