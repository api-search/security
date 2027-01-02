---
anonymous_access: true
api_key_in: []
api_specs:
- filename: lymi-io-openapi-generated.yml
  format: yaml
  label: LYMI Marketplace API
  slug: lymi-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lymi-io/openapi/_ae-authored/lymi-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: LYMI Marketplace Authentication
name_suffix: Authentication
oauth_flows: []
overview: LYMI Marketplace declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: LYMI Marketplace
provider_slug: lymi-io
scheme_count: 1
schemes:
- description: The published MCP server card declares "authentication":{"required":false}. No API key, OAuth or bearer scheme is documented.
  evidence: '"authentication":{"required":false}'
  surface: MCP server (https://lymi.io/mcp, streamable-http)
  type: none
slug: lymi-io-authentication
source_filename: lymi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://lymi.io/.well-known/mcp/server-card.json\nname: LYMI Marketplace authentication\nschemes:\n- type: none\n  surface: MCP server (https://lymi.io/mcp, streamable-http)\n  description: The published MCP server card declares \"authentication\":{\"required\":false}. No API key, OAuth or bearer scheme is documented.\n  evidence: '\"authentication\":{\"required\":false}'\nnote: Lymi.io publishes no OpenAPI contract and no authentication docs page. The only programmatic surface is the MCP server, which its server card (fetched 2026-12-24, HTTP 200) says needs no authentication. try_agent is described as \"Free demo, no account needed.\" Purchases happen by handing a human a checkout link (card, PayPal, Apple Pay, Google Pay), not through an authenticated API call.\n"
source_yaml_url: https://artifacts.apis.io/lymi-io/authentication/lymi-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Marketplace
- MCP
- Automation
- Chatbots
---
