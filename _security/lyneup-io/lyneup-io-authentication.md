---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: LYNEUP Authentication
name_suffix: Authentication
oauth_flows: []
overview: LYNEUP declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LYNEUP
provider_slug: lyneup-io
scheme_count: 2
schemes:
- applies_to: https://www.lyneup.io/mcp
  description: 'Public MCP server: "It is free, read-only, and needs no account."'
  name: none
  type: none
- applies_to: https://www.lyneup.io/mcp/account
  description: 'Signed-in MCP server: "Your AI app opens a LYNEUP sign-in page; enter your email and the code we send you."'
  flows:
    authorizationCode:
      authorizationUrl: https://www.lyneup.io/api/auth/mcp/authorize
      refreshUrl: https://www.lyneup.io/api/auth/mcp/token
      tokenUrl: https://www.lyneup.io/api/auth/mcp/token
  issuer: https://www.lyneup.io
  name: lyneup-mcp-oauth
  pkce:
  - S256
  registration_endpoint: https://www.lyneup.io/api/auth/mcp/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: lyneup-io-authentication
source_filename: lyneup-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://www.lyneup.io/.well-known/oauth-authorization-server\n- https://www.lyneup.io/.well-known/oauth-protected-resource\n- https://www.lyneup.io/ai\ndocs: https://www.lyneup.io/ai\nschemes:\n- name: none\n  type: none\n  applies_to: https://www.lyneup.io/mcp\n  description: 'Public MCP server: \"It is free, read-only, and needs no account.\"'\n- name: lyneup-mcp-oauth\n  type: oauth2\n  applies_to: https://www.lyneup.io/mcp/account\n  issuer: https://www.lyneup.io\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.lyneup.io/api/auth/mcp/authorize\n      tokenUrl: https://www.lyneup.io/api/auth/mcp/token\n      refreshUrl: https://www.lyneup.io/api/auth/mcp/token\n  registration_endpoint: https://www.lyneup.io/api/auth/mcp/register\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n\
  \  description: 'Signed-in MCP server: \"Your AI app opens a LYNEUP sign-in page; enter your email and the code we send you.\"'\nsummary: Anonymous read-only MCP plus an OAuth 2.1-style (authorization code + PKCE, dynamic client registration, OIDC scopes) signed-in MCP server, advertised via RFC 9728 protected-resource and RFC 8414 authorization-server metadata.\n"
source_yaml_url: https://artifacts.apis.io/lyneup-io/authentication/lyneup-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Music
- Festivals
- Event
- Mobile App
- MCP
- Agents
---
