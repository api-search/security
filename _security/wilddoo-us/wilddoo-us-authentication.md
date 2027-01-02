---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tahoe Data Connector (Wild Do Ó Consultancy) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tahoe Data Connector (Wild Do Ó Consultancy) declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tahoe Data Connector (Wild Do Ó Consultancy)
provider_slug: wilddoo-us
scheme_count: 1
schemes:
- authorization_url: https://mcp.wilddoo.us/authorize
  dynamic_client_registration: https://mcp.wilddoo.us/register
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  - client_credentials
  metadata: https://mcp.wilddoo.us/.well-known/oauth-authorization-server
  note: Sign-in by email and a 6-digit one-time code valid for 10 minutes; no password; up to 3 live connections per account.
  token_url: https://mcp.wilddoo.us/token
  type: oauth2
slug: wilddoo-us-authentication
source_filename: wilddoo-us-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Tahoe Data Connector authentication\ngenerated: '2026-12-17'\nmethod: searched\nsource: https://wilddoo.us/platform/tahoe/docs/\ndocs: https://wilddoo.us/platform/tahoe/docs/\nschemes:\n- type: oauth2\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  - client_credentials\n  authorization_url: https://mcp.wilddoo.us/authorize\n  token_url: https://mcp.wilddoo.us/token\n  dynamic_client_registration: https://mcp.wilddoo.us/register\n  metadata: https://mcp.wilddoo.us/.well-known/oauth-authorization-server\n  note: Sign-in by email and a 6-digit one-time code valid for 10 minutes; no password;\n    up to 3 live connections per account.\n"
source_yaml_url: https://artifacts.apis.io/wilddoo-us/authentication/wilddoo-us-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Public Data
- Government Data
- Economic Data
- SEC Form D
- Census
- Read Only
---
