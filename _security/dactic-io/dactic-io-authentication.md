---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Dactic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dactic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dactic
provider_slug: dactic-io
scheme_count: 2
schemes:
- dynamic_client_registration: https://mcp.app.dactic.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.app.dactic.io/oauth2/authorize
      pkce: S256
      refresh: true
      tokenUrl: https://mcp.app.dactic.io/oauth2/token
  name: Dactic OAuth (MCP)
  note: 'Authorization server metadata reports dactic_status: cognito_resource_server.'
  scopes:
  - openid
  - offline_access
  - mcp/mcp:tools
  - mcp/mcp:fleet
  - mcp/mcp:ground
  - mcp/mcp:knowledge
  - mcp/mcp:usage:org
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
- name: Dactic tenant token
  note: 'Per /mcp/status: "Scripts and Cursor can still send Authorization: Bearer dctk_…"; OAuth is the preferred method.'
  prefix: dctk_
  scheme: bearer
  type: http
slug: dactic-io-authentication
source_filename: dactic-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.app.dactic.io/.well-known/oauth-authorization-server\n- https://mcp.app.dactic.io/.well-known/oauth-protected-resource\n- https://mcp.app.dactic.io/mcp/status\n- https://github.com/Dactic-Monday/dactic-mcp\ndocs: https://github.com/Dactic-Monday/dactic-mcp\nschemes:\n- type: oauth2\n  name: Dactic OAuth (MCP)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.app.dactic.io/oauth2/authorize\n      tokenUrl: https://mcp.app.dactic.io/oauth2/token\n      pkce: S256\n      refresh: true\n  dynamic_client_registration: https://mcp.app.dactic.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  scopes:\n  - openid\n  - offline_access\n  - mcp/mcp:tools\n  - mcp/mcp:fleet\n  - mcp/mcp:ground\n  - mcp/mcp:knowledge\n  - mcp/mcp:usage:org\n  note: 'Authorization server metadata reports dactic_status: cognito_resource_server.'\n- type: http\n\
  \  scheme: bearer\n  name: Dactic tenant token\n  prefix: dctk_\n  note: 'Per /mcp/status: \"Scripts and Cursor can still send Authorization: Bearer dctk_…\"; OAuth is the preferred method.'\nsummary:\n  preferred: oauth\n  api_keys: dctk_ bearer tenant tokens\n  sso: SSO, SAML and SCIM on Enterprise (https://dactic.io/pricing)\n"
source_yaml_url: https://artifacts.apis.io/dactic-io/authentication/dactic-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Context Engineering
- Knowledge Management
- MCP
- Enterprise AI
---
