---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Projexion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Projexion declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Projexion
provider_slug: projexion-io
scheme_count: 1
schemes:
- authorization_endpoint: https://api.projexion.io/oauth/authorize
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.projexion.io
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://api.projexion.io/oauth/register
  scopes:
  - projexion.read
  - projexion.write
  surface: https://api.projexion.io/api/mcp
  token_endpoint: https://api.projexion.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: projexion-io-authentication
source_filename: projexion-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.projexion.io/.well-known/oauth-protected-resource\n- https://api.projexion.io/.well-known/oauth-authorization-server\n- https://www.projexion.io/mcp-docs/\ndocs: https://www.projexion.io/mcp-docs/\nsummary: The MCP server is an OAuth 2.0 protected resource. Clients discover the authorization server through RFC 9728 metadata, register dynamically, and sign the user in with an authorization-code flow using PKCE; there are no API keys (\"There's no password or key to copy around\").\nschemes:\n- name: oauth2\n  type: oauth2\n  surface: https://api.projexion.io/api/mcp\n  issuer: https://api.projexion.io\n  authorization_endpoint: https://api.projexion.io/oauth/authorize\n  token_endpoint: https://api.projexion.io/oauth/token\n  registration_endpoint: https://api.projexion.io/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n\
  \  - projexion.read\n  - projexion.write\n"
source_yaml_url: https://artifacts.apis.io/projexion-io/authentication/projexion-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Construction
- Analytics
- Business Intelligence
- MCP
- Dashboards
- KPIs
- Procore
---
