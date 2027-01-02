---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: imcooking Authentication
name_suffix: Authentication
oauth_flows: []
overview: imcooking declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: imcooking
provider_slug: cookiewarrior-io
scheme_count: 1
schemes:
- endpoint: https://imcooking.cookiewarrior.io/mcp
  evidence: POST initialize and tools/list returned HTTP 200 with no Authorization header (2026-12-24); /.well-known/oauth-protected-resource 404, /.well-known/oauth-authorization-server 404
  scope: mcp
  type: none
slug: cookiewarrior-io-authentication
source_filename: cookiewarrior-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://imcooking.cookiewarrior.io/mcp\nsummary: 'The imcooking MCP server is open: initialize and tools/list answer without any credential, and no OAuth discovery\n  documents are served.'\nschemes:\n- type: none\n  scope: mcp\n  endpoint: https://imcooking.cookiewarrior.io/mcp\n  evidence: POST initialize and tools/list returned HTTP 200 with no Authorization header (2026-12-24); /.well-known/oauth-protected-resource\n    404, /.well-known/oauth-authorization-server 404\n"
source_yaml_url: https://artifacts.apis.io/cookiewarrior-io/authentication/cookiewarrior-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Recipes
- Food
- Cooking
- Italian Cuisine
- AI Agents
---
