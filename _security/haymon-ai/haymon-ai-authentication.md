---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Haymon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Haymon declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Haymon
provider_slug: haymon-ai
scheme_count: 2
schemes:
- applies_to: Streamable HTTP transport (self-hosted)
  configure: DBMCP_HTTP_AUTH_TOKEN or http.auth_token
  name: httpBearer
  note: 'Missing or wrong tokens get 401 with WWW-Authenticate: Bearer realm="dbmcp". Loopback binds work without a token; non-loopback binds refuse to start without one.'
  scheme: bearer
  type: http
- applies_to: stdio transport (default)
  name: none-stdio
  note: The MCP client launches the server as a subprocess; no network auth.
  type: none
slug: haymon-ai-authentication
source_filename: haymon-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dbmcp.haymon.ai/features/transports/\ndocs: https://dbmcp.haymon.ai/features/transports/#authentication\nschemes:\n- name: httpBearer\n  type: http\n  scheme: bearer\n  applies_to: Streamable HTTP transport (self-hosted)\n  configure: DBMCP_HTTP_AUTH_TOKEN or http.auth_token\n  note: 'Missing or wrong tokens get 401 with WWW-Authenticate: Bearer realm=\"dbmcp\". Loopback binds work without a token; non-loopback binds refuse to start without one.'\n- name: none-stdio\n  type: none\n  applies_to: stdio transport (default)\n  note: The MCP client launches the server as a subprocess; no network auth.\n"
source_yaml_url: https://artifacts.apis.io/haymon-ai/authentication/haymon-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- MCP Server
- Database
- SQL
- Privacy
- PII Redaction
- Open Source
- AI Agents
---
