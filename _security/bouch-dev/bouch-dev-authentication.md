---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: BOUCH Authentication
name_suffix: Authentication
oauth_flows: []
overview: BOUCH declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BOUCH
provider_slug: bouch-dev
scheme_count: 1
schemes:
- applies_to:
  - https://uk-due-diligence-mcp.fly.dev/mcp
  - https://property-shared.fly.dev/mcp
  - https://uk-legal-mcp.fly.dev/mcp
  - https://uk-procurement-mcp.fly.dev/mcp
  - https://govuk-mcp.fly.dev/mcp
  - https://pinescript-mcp.fly.dev/mcp
  evidence: Each uses Streamable HTTP and needs no API key
  type: none
  verified: anonymous initialize/tools/list returned 200 (2026-12-24)
slug: bouch-dev-authentication
source_filename: bouch-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://bouch.dev/\n- https://www.bouch.dev/privacy\nsummary: The hosted MCP servers require no credentials; the provider documents \"Streamable HTTP, no API key\" and the servers\n  \"need no account\".\ndocs: https://bouch.dev/\nschemes:\n- type: none\n  applies_to:\n  - https://uk-due-diligence-mcp.fly.dev/mcp\n  - https://property-shared.fly.dev/mcp\n  - https://uk-legal-mcp.fly.dev/mcp\n  - https://uk-procurement-mcp.fly.dev/mcp\n  - https://govuk-mcp.fly.dev/mcp\n  - https://pinescript-mcp.fly.dev/mcp\n  evidence: Each uses Streamable HTTP and needs no API key\n  verified: anonymous initialize/tools/list returned 200 (2026-12-24)\n"
source_yaml_url: https://artifacts.apis.io/bouch-dev/authentication/bouch-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- UK Public Data
- Due Diligence
- Property
- Legal
- Procurement
- Government
- Open Source
- AI Agents
---
