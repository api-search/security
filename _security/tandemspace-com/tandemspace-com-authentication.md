---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Tandem Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tandem declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tandem
provider_slug: tandemspace-com
scheme_count: 1
schemes:
- applies_to: https://tandemspace.com/api/mcp/data
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://tandemspace.com/api/mcp/auth/authorize
      refreshUrl: https://tandemspace.com/api/mcp/auth/token
      scopes:
        mcp:read: Scope advertised in scopes_supported (no description published)
      tokenUrl: https://tandemspace.com/api/mcp/auth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: tandemMcpOAuth
  pkce:
  - S256
  registration_endpoint: https://tandemspace.com/api/mcp/auth/register
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
slug: tandemspace-com-authentication
source_filename: tandemspace-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Tandem authentication\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://tandemspace.com/.well-known/oauth-authorization-server\n- https://tandemspace.com/.well-known/oauth-protected-resource\ndocs: https://tandemspace.com/api/mcp/data\nsummary: >-\n  Tandem publishes no public REST API. Its one machine surface, the Tandem Data MCP server at\n  https://tandemspace.com/api/mcp/data, is protected by OAuth 2.0 bearer tokens sent in the\n  Authorization header, issued by https://tandemspace.com/api/mcp/auth using the authorization-code\n  grant with PKCE (S256); refresh tokens and dynamic client registration are advertised. Read from the\n  published metadata only; no token, authorize or register endpoint was called.\nschemes:\n- name: tandemMcpOAuth\n  type: oauth2\n  applies_to: https://tandemspace.com/api/mcp/data\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://tandemspace.com/api/mcp/auth/authorize\n      tokenUrl:\
  \ https://tandemspace.com/api/mcp/auth/token\n      refreshUrl: https://tandemspace.com/api/mcp/auth/token\n      scopes:\n        mcp:read: Scope advertised in scopes_supported (no description published)\n  pkce: [S256]\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none, client_secret_post]\n  registration_endpoint: https://tandemspace.com/api/mcp/auth/register\n"
source_yaml_url: https://artifacts.apis.io/tandemspace-com/authentication/tandemspace-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Commercial Real Estate
- Office Space
- Leasing
- Real Estate Brokerage
- Marketplace
- PropTech
- MCP
---
