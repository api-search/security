---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: BUYERO Authentication
name_suffix: Authentication
oauth_flows: []
overview: BUYERO declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BUYERO
provider_slug: buyero-io
scheme_count: 1
schemes:
- applies_to:
  - https://buyero.io/api/yachts
  - https://buyero.io/api/buyer-requests
  - https://buyero.io/api/services
  - https://buyero.io/mcp
  evidence: Access BUYERO's public yacht intelligence through read-only JSON feeds. No API key is required.
  name: anonymous
  type: none
slug: buyero-io-authentication
source_filename: buyero-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://buyero.io/ai-agents\ndocs: https://buyero.io/ai-agents\nsummary: All of BUYERO's published surfaces are keyless. The public JSON feeds (GET /api/yachts, /api/buyer-requests, /api/services) and the remote MCP server (https://buyero.io/mcp) need no credentials. The docs say \"No API key is required\" for both. No OpenAPI or securitySchemes are published.\nschemes:\n- type: none\n  name: anonymous\n  applies_to:\n  - https://buyero.io/api/yachts\n  - https://buyero.io/api/buyer-requests\n  - https://buyero.io/api/services\n  - https://buyero.io/mcp\n  evidence: \"Access BUYERO's public yacht intelligence through read-only JSON feeds. No API key is required.\"\n"
source_yaml_url: https://artifacts.apis.io/buyero-io/authentication/buyero-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Yachts
- Marine
- Marketplace
- Brokerage
- Data Feeds
- MCP
---
