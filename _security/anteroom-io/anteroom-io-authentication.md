---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Anteroom Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anteroom declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Anteroom
provider_slug: anteroom-io
scheme_count: 1
schemes:
- evidence: 'server card "authentication": {"required": false}; README "Authentication: None required (free, no API key)"; anonymous initialize and tools/list returned HTTP 200 on 2026-12-24'
  surface: https://anteroom.io/api/mcp
  type: none
slug: anteroom-io-authentication
source_filename: anteroom-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://anteroom.io/.well-known/mcp/server-card.json\ndocs: https://github.com/orthus-studio/anteroom-mcp\nsummary: The only published programmatic surface, the remote MCP server at https://anteroom.io/api/mcp, requires\n  no authentication. The consumer web app signs users in through Clerk (clerk.anteroom.io), which is not an API\n  surface.\nschemes:\n- type: none\n  surface: https://anteroom.io/api/mcp\n  evidence: 'server card \"authentication\": {\"required\": false}; README \"Authentication: None required (free, no\n    API key)\"; anonymous initialize and tools/list returned HTTP 200 on 2026-12-24'\n"
source_yaml_url: https://artifacts.apis.io/anteroom-io/authentication/anteroom-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Job
- Hiring
- Layoffs
- WARN Act
- Resume
- Careers
- Labor Market Data
- MCP
---
