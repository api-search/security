---
anonymous_access: true
api_key_in: []
api_specs:
- filename: adsandagents-com-agents-json-api-openapi.yml
  format: yaml
  label: Ads & Agents Agents.json API
  slug: adsandagents-com-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-agents-json-api-openapi.yml
- filename: adsandagents-com-fit-check-api-openapi.yml
  format: yaml
  label: Ads & Agents Fit Check API
  slug: adsandagents-com-fit-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-fit-check-api-openapi.yml
- filename: adsandagents-com-mcp-api-openapi.yml
  format: yaml
  label: Ads & Agents MCP API
  slug: adsandagents-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-mcp-api-openapi.yml
- filename: adsandagents-com-well-known-api-openapi.yml
  format: yaml
  label: Ads & Agents .well Known API
  slug: adsandagents-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Ads & Agents Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ads & Agents declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ads & Agents
provider_slug: adsandagents-com
scheme_count: 1
schemes:
- applies_to:
  - openapi/adsandagents-com-openapi.yml
  - https://adsandagents.com/api/mcp
  evidence: 'MCP server: `https://adsandagents.com/api/mcp` (Streamable HTTP, no sign-in)'
  name: anonymous
  type: none
slug: adsandagents-com-authentication
source_filename: adsandagents-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://adsandagents.com/agent-brief.md; https://adsandagents.com/.well-known/mcp/server-card.json; https://adsandagents.com/openapi.json\nsummary: No authentication. The OpenAPI declares no securitySchemes, the MCP server card declares authentication.required false with no schemes, and the agent brief describes the MCP server as \"Streamable\n  HTTP, no sign-in\". Anonymous initialize and tools/list returned HTTP 200.\nschemes:\n- type: none\n  name: anonymous\n  applies_to:\n  - openapi/adsandagents-com-openapi.yml\n  - https://adsandagents.com/api/mcp\n  evidence: 'MCP server: `https://adsandagents.com/api/mcp` (Streamable HTTP, no sign-in)'\ndocs: https://adsandagents.com/agent-brief.md\n"
source_yaml_url: https://artifacts.apis.io/adsandagents-com/authentication/adsandagents-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing
- Advertising
- AI Agents
- MCP
- A2A
- United Kingdom
---
