---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Current Authentication
name_suffix: Authentication
oauth_flows: []
overview: Current declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Current
provider_slug: joincurrent-io
scheme_count: 1
schemes:
- applies_to:
  - HTTP API https://joincurrent.io/v1
  - MCP Streamable HTTP endpoint https://joincurrent.io/api/mcp
  description: 'Every request sends a token as Authorization: Bearer <token> : one from Settings → Agent tokens, or the command''s own ( current login ).'
  header: Authorization
  in: header
  name: bearerToken
  scheme: bearer
  token_sources:
  - Settings → Agent tokens (created in the web app; revocable there)
  - current login (device-code style flow - "current login shows a code and a link. Open it anywhere you are signed in to Current and allow the code; the command keeps its own token, which you can revoke in Settings → Agent tokens.")
  type: http
slug: joincurrent-io-authentication
source_filename: joincurrent-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://joincurrent.io/developers\ndocs: https://joincurrent.io/developers\nnote: No OpenAPI is held (the documented https://joincurrent.io/v1/openapi.json answered 404 to an anonymous GET on 2026-12-17), so this profile is read from the developers page only.\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'Every request sends a token as Authorization: Bearer <token> : one from Settings → Agent tokens, or the command''s own ( current login ).'\n  applies_to:\n  - HTTP API https://joincurrent.io/v1\n  - MCP Streamable HTTP endpoint https://joincurrent.io/api/mcp\n  token_sources:\n  - Settings → Agent tokens (created in the web app; revocable there)\n  - current login (device-code style flow - \"current login shows a code and a link. Open it anywhere you are signed in to Current and allow the code; the command keeps its own token, which you can revoke in Settings\
  \ → Agent tokens.\")\noauth:\n  supported: false\n  evidence: Agents that only connect with OAuth can't reach it yet; use the command or a token.\nauthorization_model: Tokens act with \"the permissions of the token they sign in with\"; GET /v1/grants/explain reports whether a principal may do each verb on a resource and what decided it.\n"
source_yaml_url: https://artifacts.apis.io/joincurrent-io/authentication/joincurrent-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Coding Agents
- Developer Tools
- MCP
- Project Management
- CLI
- Y Combinator
---
