---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Haulista Authentication
name_suffix: Authentication
oauth_flows: []
overview: Haulista declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Haulista
provider_slug: haulista-io
scheme_count: 1
schemes:
- applies_to: https://mcp.haulista.io/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://haulista.io/api/mcp/oauth/authorize
      refreshUrl: https://haulista.io/api/mcp/oauth/token
      tokenUrl: https://haulista.io/api/mcp/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://haulista.io
  name: haulistaOAuth
  pkce:
  - S256
  registration_endpoint: https://haulista.io/api/mcp/oauth/register
  revocation_endpoint: https://haulista.io/api/mcp/oauth/revoke
  scopes:
  - openid
  - email
  - account:read
  - equipment:read
  - loading_plans:read
  - loading_plans:write
  - offline_access
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
  userinfo_endpoint: https://haulista.io/api/mcp/oauth/userinfo
slug: haulista-io-authentication
source_filename: haulista-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://haulista.io/.well-known/oauth-authorization-server\n- https://mcp.haulista.io/.well-known/oauth-protected-resource\n- https://haulista.io/agent-setup/prompt.md\ndocs: https://haulista.io/agent-setup/prompt.md\nsummary: 'The Haulista MCP server is protected by OAuth 2.0 Authorization Code with PKCE (S256) and dynamic client\n  registration; issuer https://haulista.io. No API key is used: the provider says \"Sign in with your Haulista account\n  when prompted. No API key is required.\"'\nschemes:\n- name: haulistaOAuth\n  type: oauth2\n  applies_to: https://mcp.haulista.io/mcp\n  issuer: https://haulista.io\n  flows:\n    authorizationCode:\n      authorizationUrl: https://haulista.io/api/mcp/oauth/authorize\n      tokenUrl: https://haulista.io/api/mcp/oauth/token\n      refreshUrl: https://haulista.io/api/mcp/oauth/token\n  registration_endpoint: https://haulista.io/api/mcp/oauth/register\n  revocation_endpoint: https://haulista.io/api/mcp/oauth/revoke\n\
  \  userinfo_endpoint: https://haulista.io/api/mcp/oauth/userinfo\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  bearer_methods:\n  - header\n  scopes:\n  - openid\n  - email\n  - account:read\n  - equipment:read\n  - loading_plans:read\n  - loading_plans:write\n  - offline_access\n"
source_yaml_url: https://artifacts.apis.io/haulista-io/authentication/haulista-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Logistics
- Load Planning
- Transportation
- Freight
- MCP
- Supply Chain
- Trucking
---
