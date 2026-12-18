---
anonymous_access: true
api_key_in: []
api_specs:
- filename: ekho-labs-mcp-api-openapi.yml
  format: yaml
  label: Ekho Labs MCP API
  slug: ekho-labs-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho-labs/openapi/ekho-labs-mcp-api-openapi.yml
- filename: ekho-labs-status-api-openapi.yml
  format: yaml
  label: Ekho Labs Status API
  slug: ekho-labs-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho-labs/openapi/ekho-labs-status-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Ekho Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ekho Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ekho Labs
provider_slug: ekho-labs
scheme_count: 1
schemes:
- applies_to:
  - publicWebsiteMcp
  - publicWebsiteMcpPreflight
  - publicReadingAssetStatus
  - publicReadingAssetStatusHead
  evidence: No token, API key, OAuth issuer, or agent registration is required.
  name: Unauthenticated public access
  oauth_discovery: No OAuth discovery metadata, agent-registration service or payment protocol is provided by this public reading interface; absent discovery paths must return HTTP 404.
  origin_restriction: Browsers must use the site's own origin; server clients need no Origin header.
  type: none
slug: ekho-labs-authentication
source_filename: ekho-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://ekholabs.com/api/public-reading.md\ndocs: https://ekholabs.com/api/public-reading.md\nsummary: The only published API surface (public website reading interface, MCP over Streamable HTTP plus /api/status) is unauthenticated. The OpenAPI declares no securitySchemes.\nschemes:\n- type: none\n  name: Unauthenticated public access\n  applies_to: [publicWebsiteMcp, publicWebsiteMcpPreflight, publicReadingAssetStatus, publicReadingAssetStatusHead]\n  evidence: \"No token, API key, OAuth issuer, or agent registration is required.\"\n  origin_restriction: \"Browsers must use the site's own origin; server clients need no Origin header.\"\n  oauth_discovery: \"No OAuth discovery metadata, agent-registration service or payment protocol is provided by this public reading interface; absent discovery paths must return HTTP 404.\"\n"
source_yaml_url: https://artifacts.apis.io/ekho-labs/authentication/ekho-labs-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Inventory Planning
- Replenishment
- Supply Chain
- Logistics
- Freight
- AI Agents
- MCP
---
