---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vimcal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vimcal declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vimcal
provider_slug: vimcal
scheme_count: 1
schemes:
- applies_to: https://mcp.vimcal.com/mcp
  description: OAuth 2.1 authorization code flow with PKCE (S256), advertised by the MCP server's protected-resource and authorization-server metadata. The docs describe the user experience - sign in to a Vimcal account, then allow the AI client access to the Vimcal calendar.
  dynamic_client_registration: https://mcp.vimcal.com/register (advertised, not exercised)
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.vimcal.com/authorize
      pkce: S256
      revocationUrl: https://mcp.vimcal.com/revoke
      tokenUrl: https://mcp.vimcal.com/token
  name: vimcal-mcp-oauth
  scopes:
  - vimcal:calendar
  type: oauth2
slug: vimcal-authentication
source_filename: vimcal-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.vimcal.com/advanced-features/mcp
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.vimcal.com/advanced-features/mcp\nsources:\n- https://docs.vimcal.com/advanced-features/mcp\n- https://mcp.vimcal.com/.well-known/oauth-protected-resource/mcp\n- https://mcp.vimcal.com/.well-known/oauth-authorization-server\ndocs: https://docs.vimcal.com/advanced-features/mcp\nschemes:\n- name: vimcal-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.vimcal.com/mcp\n  description: OAuth 2.1 authorization code flow with PKCE (S256), advertised by the MCP server's protected-resource and authorization-server metadata. The docs describe the user experience - sign in to a Vimcal account, then allow the AI client access to the Vimcal calendar.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.vimcal.com/authorize\n      tokenUrl: https://mcp.vimcal.com/token\n      revocationUrl: https://mcp.vimcal.com/revoke\n      pkce: S256\n  scopes:\n  - vimcal:calendar\n  dynamic_client_registration: https://mcp.vimcal.com/register\
  \ (advertised, not exercised)\nnote: Vimcal publishes no REST API, OpenAPI or API keys; the MCP server is the only documented programmatic surface. Endpoint values come from the metadata documents recorded in mcp/vimcal-mcp.yml; none of the auth endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/vimcal/authentication/vimcal-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Calendar
- Scheduling
- Productivity
- Meetings
- Artificial Intelligence
- Executive Assistants
---
