---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shopgeo-dev-tools-api-openapi.yml
  format: yaml
  label: ShopGEO Tools API
  slug: shopgeo-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopgeo-dev/openapi/shopgeo-dev-tools-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ShopGEO Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShopGEO secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ShopGEO
provider_slug: shopgeo-dev
scheme_count: 2
schemes:
- description: 'Workspace / bearer API key, header "Authorization: Bearer sg_live_<your_token>"; the same key works for REST, MCP and the web app.'
  header: Authorization
  key_prefix: sg_live_
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/shopgeo-dev-openapi.yml
  type: http
- description: 'Accountless pay-per-call payment in USDC on Base (x402), advertised in /.well-known/mcp.json (x402_supported: true) and the MCP server card (schemes bearer, x402).'
  name: x402
  sources:
  - https://shopgeo.dev/.well-known/mcp.json
  - https://shopgeo.dev/llms.txt
  type: x402
slug: shopgeo-dev-authentication
source_filename: shopgeo-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://shopgeo.dev/developers\n- https://shopgeo.dev/llms.txt\n- https://shopgeo.dev/.well-known/mcp.json\n- openapi/shopgeo-dev-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/shopgeo-dev-openapi.yml\n  description: 'Workspace / bearer API key, header \"Authorization: Bearer sg_live_<your_token>\";\n    the same key works for REST, MCP and the web app.'\n  key_prefix: sg_live_\n  header: Authorization\n- name: x402\n  type: x402\n  description: 'Accountless pay-per-call payment in USDC on Base (x402), advertised\n    in /.well-known/mcp.json (x402_supported: true) and the MCP server card (schemes\n    bearer, x402).'\n  sources:\n  - https://shopgeo.dev/.well-known/mcp.json\n  - https://shopgeo.dev/llms.txt\ndocs: https://shopgeo.dev/developers\nnotes:\n- Free 50 starter credits are issued after email verification (developers page); no\n \
  \ OAuth is offered (/.well-known/oauth-protected-resource and oauth-authorization-server\n  both 404).\n"
source_yaml_url: https://artifacts.apis.io/shopgeo-dev/authentication/shopgeo-dev-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Generative Engine Optimization
- AI Search Visibility
- E-Commerce
- MCP
- Marketing
- SEO
- x402
---
