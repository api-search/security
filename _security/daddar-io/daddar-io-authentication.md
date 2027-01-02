---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Daddario Tech Solutions Authentication
name_suffix: Authentication
oauth_flows: []
overview: Daddario Tech Solutions declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Daddario Tech Solutions
provider_slug: daddar-io
scheme_count: 2
schemes:
- client_registration: CIMD (client ID metadata documents) and dynamic /register; MCP_CLIENT_REGISTRATION_SECRET for Cursor OAuth
  endpoints:
  - /authorize
  - /token
  - /register
  flows:
  - authorizationCode (PKCE)
  note: Hosted on the customer self-hosted server; /authorize is available only when MCP_OAUTH_ADMIN_PASSWORD is set. Used by Claude.ai and ChatGPT custom connectors.
  type: oauth2
- note: Tokens generated with the bundled auth-cli (docker exec -it whmcs-mcp node dist/scripts/auth-cli.js generate --name "Cursor" --scopes "mcp:read,mcp:write"). Used by Cursor and local clients.
  scheme: bearer
  type: http
slug: daddar-io-authentication
source_filename: daddar-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: WHMCS MCP Server authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://daddar.io/whmcs-mcp/docs\n- https://github.com/daddariotech/whmcs-mcp/blob/main/README.md\ndocs: https://daddar.io/whmcs-mcp/docs#authentication\nschemes:\n- type: oauth2\n  flows:\n  - authorizationCode (PKCE)\n  client_registration: CIMD (client ID metadata documents) and dynamic /register; MCP_CLIENT_REGISTRATION_SECRET for Cursor OAuth\n  endpoints:\n  - /authorize\n  - /token\n  - /register\n  note: Hosted on the customer self-hosted server; /authorize is available only when MCP_OAUTH_ADMIN_PASSWORD is set. Used by Claude.ai and ChatGPT custom connectors.\n- type: http\n  scheme: bearer\n  note: Tokens generated with the bundled auth-cli (docker exec -it whmcs-mcp node dist/scripts/auth-cli.js generate --name \"Cursor\" --scopes \"mcp:read,mcp:write\"). Used by Cursor and local clients.\nupstream:\n  note: The server authenticates to WHMCS with a WHMCS API credential (WHMCS_IDENTIFIER\
  \ / WHMCS_SECRET) and optional WHMCS_ACCESS_KEY.\nalways_on: Since v2.1.0 authentication is always enforced in HTTP mode.\n"
source_yaml_url: https://artifacts.apis.io/daddar-io/authentication/daddar-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- WHMCS
- Web Hosting
- Domains
- Email
- Billing
- AI Agents
---
