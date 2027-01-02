---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DBCode Authentication
name_suffix: Authentication
oauth_flows: []
overview: DBCode declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: DBCode
provider_slug: dbcode-io
scheme_count: 3
schemes:
- applies_to: DBCode MCP HTTP server (http://localhost:5002/mcp)
  discovery: http://localhost:5002/.well-known/oauth-authorization-server
  flow: authorizationCode
  name: mcp-http-oauth
  note: On first connection the editor shows an approval dialog (client ID, redirect URI, scopes); approving mints an access token the client reuses. Setting dbcode.ai.mcp.authorization selects OAuth (default) or None.
  pkce: true
  type: oauth2
- applies_to: DBCode MCP HTTP server when dbcode.ai.mcp.authorization is None
  name: mcp-http-none
  note: Every request to /mcp is accepted without credentials. Only for local development or trusted environments.
  type: none
- applies_to: dbcode CLI and dbcode mcp (stdio)
  name: local-user
  note: Uses saved connections and secret storage (Keychain prompt on macOS), or a connection URL via DBCODE_URL; Pro features use the licence the editor stored on the machine.
  type: local
slug: dbcode-io-authentication
source_filename: dbcode-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://dbcode.io/docs/ai/mcp\n- https://dbcode.io/docs/cli/connections\ndocs: https://dbcode.io/docs/ai/mcp\nsummary: No hosted API credentials exist. The localhost HTTP MCP server authenticates clients with OAuth 2.0 Authorization Code + PKCE (default) or no auth; the stdio MCP server and CLI run as the local user with the editor's saved connection secrets.\nschemes:\n- name: mcp-http-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  applies_to: DBCode MCP HTTP server (http://localhost:5002/mcp)\n  discovery: http://localhost:5002/.well-known/oauth-authorization-server\n  note: On first connection the editor shows an approval dialog (client ID, redirect URI, scopes); approving mints an access token the client reuses. Setting dbcode.ai.mcp.authorization selects OAuth (default) or None.\n- name: mcp-http-none\n  type: none\n  applies_to: DBCode MCP HTTP server when dbcode.ai.mcp.authorization is None\n  note:\
  \ Every request to /mcp is accepted without credentials. Only for local development or trusted environments.\n- name: local-user\n  type: local\n  applies_to: dbcode CLI and dbcode mcp (stdio)\n  note: Uses saved connections and secret storage (Keychain prompt on macOS), or a connection URL via DBCODE_URL; Pro features use the licence the editor stored on the machine.\n"
source_yaml_url: https://artifacts.apis.io/dbcode-io/authentication/dbcode-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Database
- Database Client
- SQL
- Developer Tools
- VS Code Extension
- MCP
- CLI
- AI Agents
---
