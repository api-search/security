---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Invest Global Authentication
name_suffix: Authentication
oauth_flows: []
overview: Invest Global declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Invest Global
provider_slug: investglobal-io
scheme_count: 2
schemes:
- bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://investglobal.io/oauth/authorize
      pkce: S256
      refresh: true
      registrationUrl: https://investglobal.io/oauth/register
      scopes:
        mcp:read: Read access to the Invest Global MCP tools
      tokenUrl: https://investglobal.io/oauth/token
  name: oauth2
  surface: https://investglobal.io/mcp
  token_endpoint_auth_methods:
  - none
  type: oauth2
- name: none
  note: 'Server card: authentication required false; "Open surface with public data only, rate limited per caller".'
  surface: https://investglobal.io/mcp/chatgpt
  type: none
slug: investglobal-io-authentication
source_filename: investglobal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://investglobal.io/.well-known/oauth-protected-resource\n- https://investglobal.io/.well-known/oauth-authorization-server\n- https://investglobal.io/connector\ndocs: https://investglobal.io/connector\nsummary: The only programmatic surface is the remote MCP connector. It is protected by OAuth 2.0 authorization code\n  with PKCE (S256) and dynamic client registration; public clients (token_endpoint_auth_methods none); the user\n  signs in with a one-time emailed link, no password. An unauthenticated open MCP surface (/mcp/chatgpt) serves\n  public data only.\nschemes:\n- name: oauth2\n  type: oauth2\n  surface: https://investglobal.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://investglobal.io/oauth/authorize\n      tokenUrl: https://investglobal.io/oauth/token\n      registrationUrl: https://investglobal.io/oauth/register\n      refresh: true\n      pkce: S256\n      scopes:\n        mcp:read:\
  \ Read access to the Invest Global MCP tools\n  bearer_methods:\n  - header\n  token_endpoint_auth_methods:\n  - none\n- name: none\n  type: none\n  surface: https://investglobal.io/mcp/chatgpt\n  note: 'Server card: authentication required false; \"Open surface with public data only, rate limited per caller\".'\n"
source_yaml_url: https://artifacts.apis.io/investglobal-io/authentication/investglobal-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Investing
- Emerging Markets
- Country Data
- Research
- Real Estate
- Investment Migration
- MCP
---
