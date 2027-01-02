---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Fine Goods Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fine Goods declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Fine Goods
provider_slug: finegoods-io
scheme_count: 1
schemes:
- description: The gift catalog MCP server requires no authentication (server card authentication.required false; registry description "Free, read-only, no API key"). initialize and tools/list answered HTTP 200 anonymously.
  surface: https://finegoods.io/api/mcp/
  type: none
slug: finegoods-io-authentication
source_filename: finegoods-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Fine Goods authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://finegoods.io/.well-known/mcp/server-card.json\nschemes:\n- type: none\n  surface: https://finegoods.io/api/mcp/\n  description: The gift catalog MCP server requires no authentication (server card authentication.required false; registry description \"Free, read-only, no API key\"). initialize and tools/list answered HTTP 200 anonymously.\nnote: /.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server return 404 on finegoods.io.\n"
source_yaml_url: https://artifacts.apis.io/finegoods-io/authentication/finegoods-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Gifts
- E-Commerce
- Affiliate Marketing
- MCP
- Personalization
- Shopping
---
