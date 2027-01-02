---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Brandlio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Brandlio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Brandlio
provider_slug: brandlio-io
scheme_count: 2
schemes:
- authorization_url: https://mcp.brandlio.io/oauth/authorize
  discovery:
  - https://mcp.brandlio.io/.well-known/oauth-protected-resource/api/mcp
  - https://mcp.brandlio.io/.well-known/oauth-authorization-server
  - https://mcp.brandlio.io/.well-known/openid-configuration
  dynamic_client_registration: Client ID Metadata Documents; registration_endpoint advertised
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  note: 'On a 401 the server returns WWW-Authenticate: Bearer resource_metadata="..." (observed 2026-12-24).'
  pkce: true
  scopes:
  - openid
  - email
  token_url: https://mcp.brandlio.io/oauth/token
  type: oauth2
- alternate: 'URL mode: https://mcp.brandlio.io/api/mcp/t/<token> (docs warn of higher exposure surface)'
  in: header
  key_prefix: blio_pat_
  name: personal-access-token
  properties:
  - brand scoping
  - rate limited (429 + Retry-After)
  - audit logged
  - revocable / expiring
  scheme: bearer
  type: http
slug: brandlio-io-authentication
source_filename: brandlio-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/brandlio-io/brandlio-mcp/blob/main/docs/authentication.md\ndocs: https://github.com/brandlio-io/brandlio-mcp/blob/main/docs/authentication.md\nsummary: Brandlio MCP is a remote MCP server; identity travels with each request as a Bearer token obtained via OAuth 2.1 + PKCE (recommended) or a Personal Access Token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  dynamic_client_registration: Client ID Metadata Documents; registration_endpoint advertised\n  authorization_url: https://mcp.brandlio.io/oauth/authorize\n  token_url: https://mcp.brandlio.io/oauth/token\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - openid\n  - email\n  discovery:\n  - https://mcp.brandlio.io/.well-known/oauth-protected-resource/api/mcp\n  - https://mcp.brandlio.io/.well-known/oauth-authorization-server\n  - https://mcp.brandlio.io/.well-known/openid-configuration\n \
  \ note: 'On a 401 the server returns WWW-Authenticate: Bearer resource_metadata=\"...\" (observed 2026-12-24).'\n- name: personal-access-token\n  type: http\n  scheme: bearer\n  key_prefix: blio_pat_\n  in: header\n  alternate: 'URL mode: https://mcp.brandlio.io/api/mcp/t/<token> (docs warn of higher exposure surface)'\n  properties:\n  - brand scoping\n  - rate limited (429 + Retry-After)\n  - audit logged\n  - revocable / expiring\n"
source_yaml_url: https://artifacts.apis.io/brandlio-io/authentication/brandlio-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- Marketing
- Advertising
- E-Commerce
- Analytics
- AI Agents
- PPC
---
