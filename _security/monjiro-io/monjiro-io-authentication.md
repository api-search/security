---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Monjiro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monjiro declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Monjiro
provider_slug: monjiro-io
scheme_count: 2
schemes:
- authorization_endpoint: https://app.monjiro.io/oauth/authorize
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  note: A connection made by signing in stays usable unless unused for 30 days.
  pkce: S256
  registration_endpoint: https://app.monjiro.io/api/oauth/register
  scopes:
  - projects:read
  - projects:write
  token_endpoint: https://app.monjiro.io/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- header: 'Authorization: Bearer <token>'
  name: mcp-token
  note: Created under "MCP tokens" in account settings for one organization, expiration 30 days, 90 days or 1 year, shown only once.
  scheme: bearer
  type: http
slug: monjiro-io-authentication
source_filename: monjiro-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.monjiro.io/.well-known/oauth-authorization-server\ndocs: https://monjiro.io/en/edlmjihodrag\nsummary: The Monjiro MCP server accepts OAuth 2.x authorization-code with PKCE (S256) and dynamic client registration, or a Bearer MCP token issued in account settings.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  authorization_endpoint: https://app.monjiro.io/oauth/authorize\n  token_endpoint: https://app.monjiro.io/api/oauth/token\n  registration_endpoint: https://app.monjiro.io/api/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - projects:read\n  - projects:write\n  note: A connection made by signing in stays usable unless unused for 30 days.\n- name: mcp-token\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <token>'\n  note: Created under \"MCP tokens\" in account settings for\
  \ one organization, expiration 30 days, 90 days or 1 year, shown only once.\n"
source_yaml_url: https://artifacts.apis.io/monjiro-io/authentication/monjiro-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Documentation
- Knowledge Base
- AI Chat
- MCP
- Help Center
- Developer Portal
- Japan
---
