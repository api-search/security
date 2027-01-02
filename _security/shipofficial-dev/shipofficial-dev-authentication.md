---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ShipOfficial Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShipOfficial declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ShipOfficial
provider_slug: shipofficial-dev
scheme_count: 2
schemes:
- applies_to: https://mcp.shipofficial.dev/billbee/mcp
  headers:
  - X-Upstream-Billbee-Api-Key
  - X-Upstream-Billbee-Api-Password
  - X-Upstream-Billbee-Username
  in: header
  name: upstream-passthrough-headers
  note: Listing tools needs no credentials; tool calls require them.
  type: apiKey
- applies_to: https://mcp.shipofficial.dev/u/{slug}/mcp
  headers:
  - X-Upstream-*
  in: header
  name: upstream-passthrough-generic
  source: https://shipofficial.dev/pricing/
  type: apiKey
slug: shipofficial-dev-authentication
source_filename: shipofficial-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://shipofficial.dev/guides/billbee-mcp-server/\ndocs: https://shipofficial.dev/guides/billbee-mcp-server/\nsummary: 'Hosted MCP endpoints are bring-your-own-key passthrough proxies: the client sends the upstream API credentials in X-Upstream-* request headers, forwarded per request and never stored. Paid Studio workspaces use session cookies and a recovery code.'\nschemes:\n- name: upstream-passthrough-headers\n  type: apiKey\n  in: header\n  headers:\n  - X-Upstream-Billbee-Api-Key\n  - X-Upstream-Billbee-Api-Password\n  - X-Upstream-Billbee-Username\n  applies_to: https://mcp.shipofficial.dev/billbee/mcp\n  note: Listing tools needs no credentials; tool calls require them.\n- name: upstream-passthrough-generic\n  type: apiKey\n  in: header\n  headers:\n  - X-Upstream-*\n  applies_to: https://mcp.shipofficial.dev/u/{slug}/mcp\n  source: https://shipofficial.dev/pricing/\n"
source_yaml_url: https://artifacts.apis.io/shipofficial-dev/authentication/shipofficial-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- OpenAPI
- Code Generation
- Developer Tools
- AI Agents
---
