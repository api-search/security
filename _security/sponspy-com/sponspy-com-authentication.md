---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sponspy-com-tools-api-openapi.yml
  format: yaml
  label: SponSpy Tools API
  slug: sponspy-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponspy-com/openapi/sponspy-com-tools-api-openapi.yml
auth_types:
- http
- x402
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SponSpy Authentication
name_suffix: Authentication
oauth_flows: []
overview: SponSpy secures its APIs with http and x402 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SponSpy
provider_slug: sponspy-com
scheme_count: 2
schemes:
- description: Workspace key shared by the web app, REST API and MCP server; stored server-side only as a SHA-256 hash (privacy policy).
  header: 'Authorization: Bearer sp_live_<your_token>'
  key_prefix: sp_live_
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/sponspy-com-openapi.yml
  type: http
- description: 'Accountless pay-per-call in USDC on Base (llms.txt: "accountless x402 USDC on Base"; server card authentication.schemes includes x402).'
  name: x402
  sources:
  - https://sponspy.com/llms.txt
  - https://sponspy.com/.well-known/mcp/server-card.json
  type: x402
slug: sponspy-com-authentication
source_filename: sponspy-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: openapi/sponspy-com-openapi.yml; https://sponspy.com/developers; https://sponspy.com/.well-known/mcp.json\nsummary:\n  types:\n  - http\n  - x402\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/sponspy-com-openapi.yml\n  header: 'Authorization: Bearer sp_live_<your_token>'\n  key_prefix: sp_live_\n  description: Workspace key shared by the web app, REST API and MCP server; stored\n    server-side only as a SHA-256 hash (privacy policy).\n- name: x402\n  type: x402\n  description: 'Accountless pay-per-call in USDC on Base (llms.txt: \"accountless x402\n    USDC on Base\"; server card authentication.schemes includes x402).'\n  sources:\n  - https://sponspy.com/llms.txt\n  - https://sponspy.com/.well-known/mcp/server-card.json\ndocs: https://sponspy.com/developers\nonboarding: Verify an email for 50 free starter credits (no card required) at https://sponspy.com/developers\n  or /app.\n"
source_yaml_url: https://artifacts.apis.io/sponspy-com/authentication/sponspy-com-authentication.yml
summary_line: http/x402 · 2 schemes
tags:
- Company
- Creator Economy
- Influencer Marketing
- TikTok Shop
- YouTube
- Email Verification
- MCP
- x402
- Pay-per-call
---
