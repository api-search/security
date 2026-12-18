---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Bravi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bravi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Bravi
provider_slug: bravi
scheme_count: 1
schemes:
- applies_to: https://eu.pro.bravi.app/api/mcp
  authorization_endpoint: https://eu.pro.bravi.app/api/mcp-oauth/auth
  bearer_methods:
  - header
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://eu.pro.bravi.app/api/mcp-oauth
  metadata: https://eu.pro.bravi.app/api/mcp-oauth/.well-known/oauth-authorization-server
  name: mcp-oauth
  openid: true
  pkce:
  - S256
  registration_endpoint: https://eu.pro.bravi.app/api/mcp-oauth/reg
  response_types:
  - code
  revocation_endpoint: https://eu.pro.bravi.app/api/mcp-oauth/token/revocation
  scopes:
  - bravi:mcp
  - bravi:mcp:read
  - bravi:mcp:write
  - offline_access
  - openid
  token_endpoint: https://eu.pro.bravi.app/api/mcp-oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: bravi-authentication
source_filename: bravi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: https://eu.pro.bravi.app/.well-known/oauth-protected-resource/api/mcp\nsummary: The only observed machine surface, the remote MCP server \"Bravi assistant authoring\" (eu.pro.bravi.app/api/mcp), is an OAuth 2.0 protected resource. Its RFC 9728 metadata names the authorization server eu.pro.bravi.app/api/mcp-oauth, whose RFC 8414 metadata advertises the authorization-code grant with PKCE (S256), refresh tokens, public clients (token_endpoint_auth_methods none) and dynamic client registration. Nothing is documented on the public website; the values below are read from the provider's own discovery documents and no auth endpoint was called.\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://eu.pro.bravi.app/api/mcp\n  bearer_methods: [header]\n  issuer: https://eu.pro.bravi.app/api/mcp-oauth\n  metadata: https://eu.pro.bravi.app/api/mcp-oauth/.well-known/oauth-authorization-server\n  authorization_endpoint: https://eu.pro.bravi.app/api/mcp-oauth/auth\n\
  \  token_endpoint: https://eu.pro.bravi.app/api/mcp-oauth/token\n  registration_endpoint: https://eu.pro.bravi.app/api/mcp-oauth/reg\n  revocation_endpoint: https://eu.pro.bravi.app/api/mcp-oauth/token/revocation\n  grant_types: [authorization_code, refresh_token]\n  response_types: [code]\n  pkce: [S256]\n  token_endpoint_auth_methods: [none]\n  dynamic_client_registration: true\n  openid: true\n  scopes: [bravi:mcp, bravi:mcp:read, bravi:mcp:write, offline_access, openid]\n"
source_yaml_url: https://artifacts.apis.io/bravi/authentication/bravi-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Manufacturing
- Sales Enablement
- Quoting
- Product Information
- Knowledge Management
- B2B
---
