---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SkipSeek Authentication
name_suffix: Authentication
oauth_flows: []
overview: SkipSeek declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SkipSeek
provider_slug: skipseek-com
scheme_count: 1
schemes:
- description: 'The key travels in the Authorization: Bearer header. SkipSeek never accepts an API key in a URL or query string.'
  header: Authorization
  in: header
  key_issuance: Account -> API (keys are created there and shown once)
  name: bearerApiKey
  optional_on: MCP server (no key = shared demo key, with restricted tools and a shared quota)
  scheme: bearer
  type: http
slug: skipseek-com-authentication
source_filename: skipseek-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skipseek.com/mcp\ndocs: https://skipseek.com/mcp\nsummary: One SkipSeek API key, minted at Account -> API and shown once, covers both the SkipSeek API and the MCP server. It is sent as an Authorization Bearer header. Callers who send no Authorization header on the MCP server get shared demo access automatically. The REST reference (skipseek.com/api) and docs (skipseek.com/docs) are behind a Cloudflare challenge and could not be read.\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'The key travels in the Authorization: Bearer header. SkipSeek never accepts an API key in a URL or query string.'\n  key_issuance: Account -> API (keys are created there and shown once)\n  optional_on: MCP server (no key = shared demo key, with restricted tools and a shared quota)\n"
source_yaml_url: https://artifacts.apis.io/skipseek-com/authentication/skipseek-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Prediction Markets
- Forecasting
- Probabilities
- Market Data
- MCP
- AI Agents
---
