---
anonymous_access: false
api_key_in: []
auth_types: []
description: RPScripts MCP server uses OAuth 2.1 bearer tokens for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RPScripts Authentication
name_suffix: Authentication
oauth_flows: []
overview: RPScripts declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RPScripts
provider_slug: rpscripts-net
scheme_count: 1
schemes:
- evidence: your MCP client signs you in to RPScripts with OAuth 2.1, the standard MCP authorization flow.
  header: Authorization
  location: header
  name: OAuth 2.1
  type: http-bearer
slug: rpscripts-net-authentication
source_filename: rpscripts-net-authentication.yml
source_heading: Authentication Profile
source_url: https://rpscripts.net/docs/mcp/authentication/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rpscripts.net/docs/mcp/authentication/\nsources:\n- https://rpscripts.net/docs/mcp/authentication/\n- https://rpscripts.net/docs/mcp/authentication/\n- https://rpscripts.net/docs/getting-started/\n- https://rpscripts.net/docs/getting-started/server-packs/\ndescription: RPScripts MCP server uses OAuth 2.1 bearer tokens for authentication.\nschemes:\n- type: http-bearer\n  name: OAuth 2.1\n  evidence: your MCP client signs you in to RPScripts with OAuth 2.1, the standard MCP authorization flow.\n  location: header\n  header: Authorization\ndocs: https://rpscripts.net/docs/mcp/authentication/\n"
source_yaml_url: https://artifacts.apis.io/rpscripts-net/authentication/rpscripts-net-authentication.yml
summary_line: 1 scheme
tags:
- Marketplace
- Gaming
- FiveM
- Scripts
- Mods
---
