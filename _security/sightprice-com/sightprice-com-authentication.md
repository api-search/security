---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SightPrice Authentication
name_suffix: Authentication
oauth_flows: []
overview: SightPrice declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SightPrice
provider_slug: sightprice-com
scheme_count: 1
schemes:
- applies_to: https://sightprice.com/mcp
  description: 'Key created in Settings, "API & MCP" panel; shown only once, stored hashed, revocable at any time. Sent as Authorization: Bearer sp_... '
  key_prefix: sp_
  name: API key (Bearer)
  scheme: bearer
  type: http
slug: sightprice-com-authentication
source_filename: sightprice-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: SightPrice authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://sightprice.com/docs/mcp\ndocs: https://sightprice.com/docs/mcp\nschemes:\n- type: http\n  scheme: bearer\n  name: API key (Bearer)\n  description: 'Key created in Settings, \"API & MCP\" panel; shown only once, stored\n    hashed, revocable at any time. Sent as Authorization: Bearer sp_... '\n  key_prefix: sp_\n  applies_to: https://sightprice.com/mcp\n"
source_yaml_url: https://artifacts.apis.io/sightprice-com/authentication/sightprice-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Hotels
- Hospitality
- Rate Shopping
- Revenue Management
- Pricing
- MCP
- Travel
---
