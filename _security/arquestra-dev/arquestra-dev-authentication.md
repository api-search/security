---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Arquestra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arquestra declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Arquestra
provider_slug: arquestra-dev
scheme_count: 1
schemes:
- applies_to:
  - https://arquestra.dev/api/radar
  - https://arquestra.dev/api/radar/mcp
  - https://arquestra.dev/api/mcp/audit
  description: Cards and both MCP servers are free and without a key; no sign-in is needed (MCP setup page).
  type: none
slug: arquestra-dev-authentication
source_filename: arquestra-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://arquestra.dev/assets/consulting/api\ndocs: https://arquestra.dev/assets/consulting/api#limits\nschemes:\n- type: none\n  description: Cards and both MCP servers are free and without a key; no sign-in is needed (MCP setup page).\n  applies_to:\n  - https://arquestra.dev/api/radar\n  - https://arquestra.dev/api/radar/mcp\n  - https://arquestra.dev/api/mcp/audit\nsummary: Anonymous access. A free radar account (Clerk sign-in) raises rows per request to up to 500; \"Keys for scripts will come with accounts.\"\n"
source_yaml_url: https://artifacts.apis.io/arquestra-dev/authentication/arquestra-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Public Procurement
- Tenders
- Consulting
- Open Data
- Europe
- MCP
- Market Intelligence
---
