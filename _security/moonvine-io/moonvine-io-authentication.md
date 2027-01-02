---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Moonvine Authentication
name_suffix: Authentication
oauth_flows: []
overview: Moonvine declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Moonvine
provider_slug: moonvine-io
scheme_count: 2
schemes:
- authorization_url: https://go.moonvine.io/api/mcp/oauth/authorize
  discovery:
  - https://go.moonvine.io/.well-known/oauth-protected-resource
  - https://go.moonvine.io/.well-known/oauth-authorization-server
  dynamic_client_registration: true
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  pkce: S256
  registration_url: https://go.moonvine.io/api/mcp/oauth/register
  revocation_url: https://go.moonvine.io/api/mcp/oauth/revoke
  scopes:
  - moonvine:read
  - moonvine:research
  - moonvine:export
  - moonvine:reports:write
  token_endpoint_auth_methods:
  - none
  token_url: https://go.moonvine.io/api/mcp/oauth/token
  type: oauth2
- description: A Moonvine-issued bearer credential for clients configured for credential-based access; the credential determines the account and capabilities available.
  header: 'Authorization: Bearer YOUR_MOONVINE_CREDENTIAL'
  scheme: bearer
  type: http
slug: moonvine-io-authentication
source_filename: moonvine-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Moonvine authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://moonvine.io/docs/guides/moonvine-documentation/moonvine-mcp/\n- https://go.moonvine.io/.well-known/oauth-authorization-server\ndocs: https://moonvine.io/docs/guides/moonvine-documentation/moonvine-mcp/\nschemes:\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://go.moonvine.io/api/mcp/oauth/authorize\n  token_url: https://go.moonvine.io/api/mcp/oauth/token\n  revocation_url: https://go.moonvine.io/api/mcp/oauth/revoke\n  registration_url: https://go.moonvine.io/api/mcp/oauth/register\n  dynamic_client_registration: true\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - moonvine:read\n  - moonvine:research\n  - moonvine:export\n  - moonvine:reports:write\n  discovery:\n  - https://go.moonvine.io/.well-known/oauth-protected-resource\n  - https://go.moonvine.io/.well-known/oauth-authorization-server\n\
  - type: http\n  scheme: bearer\n  header: 'Authorization: Bearer YOUR_MOONVINE_CREDENTIAL'\n  description: A Moonvine-issued bearer credential for clients configured for credential-based access; the credential determines the account and capabilities available.\n"
source_yaml_url: https://artifacts.apis.io/moonvine-io/authentication/moonvine-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Marketing Intelligence
- Analytics
- SEO
- Competitive Intelligence
- AI Visibility
- MCP
---
