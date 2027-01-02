---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SkinGrind Authentication
name_suffix: Authentication
oauth_flows: []
overview: SkinGrind declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SkinGrind
provider_slug: skingrind-com
scheme_count: 2
schemes:
- applies_to: https://cloud.skingrind.com/mcp
  description: Public MCP server. "No account, no API key, nothing to install."
  name: none
  type: none
- applies_to: https://cloud.skingrind.com/mcp/pro
  authorization_server_metadata: https://cloud.skingrind.com/.well-known/oauth-authorization-server
  description: Account MCP server. "Your client opens a SkinGrind page, you sign in with Steam, you confirm. No password anywhere, and you can cut it off again later." Discovered via the MCP authorization flow (RFC 9728 protected-resource metadata, RFC 8414 authorization-server metadata) with dynamic client registration and PKCE.
  flows:
    authorizationCode:
      authorizationUrl: https://cloud.skingrind.com/oauth/authorize
      refreshable: true
      scopes:
        mcp:use: Use the account MCP server
      tokenUrl: https://cloud.skingrind.com/oauth/token
  identity_provider: Steam
  name: steam-oauth
  pkce: S256
  protected_resource_metadata: https://cloud.skingrind.com/.well-known/oauth-protected-resource/mcp/pro
  registration_endpoint: https://cloud.skingrind.com/oauth/register
  type: oauth2
slug: skingrind-com-authentication
source_filename: skingrind-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://www.skingrind.com/mcp\ndocs: https://www.skingrind.com/mcp\nschemes:\n- name: none\n  type: none\n  applies_to: https://cloud.skingrind.com/mcp\n  description: Public MCP server. \"No account, no API key, nothing to install.\"\n- name: steam-oauth\n  type: oauth2\n  applies_to: https://cloud.skingrind.com/mcp/pro\n  description: Account MCP server. \"Your client opens a SkinGrind page, you sign in with Steam, you confirm. No password anywhere,\n    and you can cut it off again later.\" Discovered via the MCP authorization flow (RFC 9728 protected-resource metadata, RFC\n    8414 authorization-server metadata) with dynamic client registration and PKCE.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://cloud.skingrind.com/oauth/authorize\n      tokenUrl: https://cloud.skingrind.com/oauth/token\n      refreshable: true\n      scopes:\n        mcp:use: Use the account MCP server\n  pkce: S256\n  registration_endpoint:\
  \ https://cloud.skingrind.com/oauth/register\n  protected_resource_metadata: https://cloud.skingrind.com/.well-known/oauth-protected-resource/mcp/pro\n  authorization_server_metadata: https://cloud.skingrind.com/.well-known/oauth-authorization-server\n  identity_provider: Steam\nprobed:\n- url: https://cloud.skingrind.com/.well-known/oauth-protected-resource/mcp/pro\n  status: 200\n- url: https://cloud.skingrind.com/.well-known/oauth-authorization-server\n  status: 200\nnote: Endpoints are read from the published metadata documents (GET only); the authorize, token and register endpoints were\n  not called.\n"
source_yaml_url: https://artifacts.apis.io/skingrind-com/authentication/skingrind-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Gaming
- Counter-Strike 2
- Skins
- Marketplace
- Trading
- Market Data
- MCP
---
