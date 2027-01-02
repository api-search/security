---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: meigu.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: meigu.io declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: meigu.io
provider_slug: meigu-io
scheme_count: 4
schemes:
- description: 'REST and MCP: Authorization: Bearer ko_live_... API key.'
  key_prefix: ko_live_
  name: Authorization
  scheme: bearer
  type: http
- description: MCP server also accepts x-meigu-api-key (formerly x-ko-api-key, still accepted).
  in: header
  name: x-meigu-api-key
  source: https://github.com/SharpLu/meigu-mcp/blob/main/server/src/auth.ts
  type: apiKey
- description: 'MCP: ?api_key= on the server URL (documented; the server source marks query transport as discouraged).'
  in: query
  name: api_key
  type: apiKey
- description: 'Keyless demo mode: REST append ?demo=true; MCP calls without a key run in demo mode.'
  type: none
slug: meigu-io-authentication
source_filename: meigu-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: meigu.io authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://github.com/SharpLu/meigu-mcp/blob/main/llms.txt\ndocs: https://github.com/SharpLu/meigu-mcp/blob/main/SECURITY.md\nschemes:\n- type: http\n  scheme: bearer\n  name: Authorization\n  description: 'REST and MCP: Authorization: Bearer ko_live_... API key.'\n  key_prefix: ko_live_\n- type: apiKey\n  in: header\n  name: x-meigu-api-key\n  description: MCP server also accepts x-meigu-api-key (formerly x-ko-api-key, still accepted).\n  source: https://github.com/SharpLu/meigu-mcp/blob/main/server/src/auth.ts\n- type: apiKey\n  in: query\n  name: api_key\n  description: 'MCP: ?api_key= on the server URL (documented; the server source marks query transport as discouraged).'\n- type: none\n  description: 'Keyless demo mode: REST append ?demo=true; MCP calls without a key run in demo mode.'\n"
source_yaml_url: https://artifacts.apis.io/meigu-io/authentication/meigu-io-authentication.yml
summary_line: 4 schemes
tags:
- Financial Data
- SEC Filings
- Institutional Holdings
- Insider Trading
- Market Data
- MCP
- AI Agents
- Fintech
---
