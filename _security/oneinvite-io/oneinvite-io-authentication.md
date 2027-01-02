---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OneInvite Authentication
name_suffix: Authentication
oauth_flows: []
overview: OneInvite declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: OneInvite
provider_slug: oneinvite-io
scheme_count: 2
schemes:
- applies_to: https://oneinvite.io/mcp
  authorizationUrl: https://oneinvite.io/oauth/authorize
  flow: authorizationCode
  issuer: https://oneinvite.io
  name: oauth2
  pkce: S256
  registrationUrl: https://oneinvite.io/oauth/register
  scopes:
  - mcp:read
  - mcp:write
  - mcp:full
  tokenUrl: https://oneinvite.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: https://oneinvite.io/mcp
  bearer_methods:
  - header
  description: Revocable personal API tokens (llms.txt); the MCP 401 says they are created via POST /api/v1/auth/me/api-tokens.
  name: personalToken
  scheme: bearer
  token_prefix: oi_mcp_
  type: http
slug: oneinvite-io-authentication
source_filename: oneinvite-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://oneinvite.io/.well-known/oauth-authorization-server\n- https://oneinvite.io/.well-known/oauth-protected-resource\n- https://oneinvite.io/.well-known/mcp/server.json\n- https://oneinvite.io/llms.txt\ndocs: https://oneinvite.io/llms.txt\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://oneinvite.io\n  authorizationUrl: https://oneinvite.io/oauth/authorize\n  tokenUrl: https://oneinvite.io/oauth/token\n  registrationUrl: https://oneinvite.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - mcp:read\n  - mcp:write\n  - mcp:full\n  applies_to: https://oneinvite.io/mcp\n- name: personalToken\n  type: http\n  scheme: bearer\n  bearer_methods:\n  - header\n  token_prefix: oi_mcp_\n  description: Revocable personal API tokens (llms.txt); the MCP 401 says they are created via POST /api/v1/auth/me/api-tokens.\n  applies_to: https://oneinvite.io/mcp\n\
  summary: 'OAuth 2.1 authorization code with PKCE (S256) and Dynamic Client Registration, public clients (token_endpoint_auth_methods: none), or a revocable personal bearer token. Discovery via RFC 8414 and RFC 9728 documents on oneinvite.io.'\n"
source_yaml_url: https://artifacts.apis.io/oneinvite-io/authentication/oneinvite-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Event
- Invitations
- RSVP
- Seating
- Photos
- Weddings
- MCP
---
