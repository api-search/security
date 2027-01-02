---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dextrading-com-stories-api-openapi.yml
  format: yaml
  label: DexTrading Stories API
  slug: dextrading-com-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dextrading-com/openapi/dextrading-com-stories-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DexTrading Authentication
name_suffix: Authentication
oauth_flows: []
overview: DexTrading declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DexTrading
provider_slug: dextrading-com
scheme_count: 2
schemes:
- description: Register your website (DexTrading account, up to 5 websites) and keep a visible link to DexTrading in the registered page HTML; the Story API then answers calls whose Origin is that domain. No API key or token.
  header: Origin
  in: header
  name: registered-origin
  type: origin-allowlist
- applies_to: https://dextrading.com/api/mcp
  description: The MCP server is free, read only and needs no sign-in.
  name: mcp-anonymous
  type: none
slug: dextrading-com-authentication
source_filename: dextrading-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dextrading.com/developers\ndocs: https://dextrading.com/developers#register\nschemes:\n- name: registered-origin\n  type: origin-allowlist\n  in: header\n  header: Origin\n  description: Register your website (DexTrading account, up to 5 websites) and keep a visible link to DexTrading in the registered page HTML; the Story API then answers calls whose Origin is that domain. No API key or token.\n- name: mcp-anonymous\n  type: none\n  applies_to: https://dextrading.com/api/mcp\n  description: The MCP server is free, read only and needs no sign-in.\nsummary: 'Story API: Origin-domain allowlist tied to a backlink check; MCP server: anonymous. OpenAPI declares no securitySchemes (Origin is a required header parameter).'\n"
source_yaml_url: https://artifacts.apis.io/dextrading-com/authentication/dextrading-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cryptocurrency
- Decentralized Exchanges
- Blockchain Analytics
- Copy Trading
- MCP
- Trading
---
