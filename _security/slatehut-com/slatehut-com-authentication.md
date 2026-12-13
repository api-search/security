---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for SlateHut MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SlateHut Authentication
name_suffix: Authentication
oauth_flows: []
overview: SlateHut declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SlateHut
provider_slug: slatehut-com
scheme_count: 2
schemes:
- evidence: Pass a Bearer token on every request.
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Workspace API keys prefixed with sh_live_ work the same as REST v1.
  header: Authorization
  location: header
  name: Workspace API key
  type: apiKey
slug: slatehut-com-authentication
source_filename: slatehut-com-authentication.yml
source_heading: Authentication Profile
source_url: https://slatehut.com/docs/mcp
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://slatehut.com/docs/mcp\nsources:\n- https://slatehut.com/docs/mcp\ndescription: Authentication methods for SlateHut MCP\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Pass a Bearer token on every request.\n  location: header\n  header: Authorization\n- type: apiKey\n  name: Workspace API key\n  evidence: Workspace API keys prefixed with sh_live_ work the same as REST v1.\n  location: header\n  header: Authorization\ndocs: https://slatehut.com/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/slatehut-com/authentication/slatehut-com-authentication.yml
summary_line: 2 schemes
tags:
- Software-as-a-Service
- Website Builder
- Artificial Intelligence
- No-Code
---
