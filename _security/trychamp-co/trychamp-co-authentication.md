---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Champ Authentication
name_suffix: Authentication
oauth_flows: []
overview: Champ declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Champ
provider_slug: trychamp-co
scheme_count: 1
schemes:
- bearer_methods_supported:
  - header
  dynamic_client_registration: https://app.trychamp.co/api/oauth2/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.trychamp.co/auth/oauth2/authorize
      pkce:
      - S256
      tokenUrl: https://app.trychamp.co/api/oauth2/token
    deviceCode:
      deviceAuthorizationUrl: https://app.trychamp.co/api/oauth2/device_authorization
      tokenUrl: https://app.trychamp.co/api/oauth2/token
  in: header
  introspection_endpoint: https://app.trychamp.co/api/oauth2/introspect
  issuer: https://app.trychamp.co
  name: oauth2
  refresh_token: true
  revocation_endpoint: https://app.trychamp.co/api/oauth2/revoke
  scopes:
  - mcp:read
  - mcp:write
  - mcp:admin
  - openid
  - email
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: trychamp-co-authentication
source_filename: trychamp-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.trychamp.co/.well-known/oauth-authorization-server\n- https://app.trychamp.co/.well-known/oauth-protected-resource\ndocs: null\nsummary: The only machine surface Champ advertises, its remote MCP server at https://app.trychamp.co/mcp, requires an OAuth 2.x bearer token in the Authorization header, issued by Champ's own authorization server at app.trychamp.co.\nschemes:\n- name: oauth2\n  type: oauth2\n  in: header\n  bearer_methods_supported: [header]\n  issuer: https://app.trychamp.co\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.trychamp.co/auth/oauth2/authorize\n      tokenUrl: https://app.trychamp.co/api/oauth2/token\n      pkce: [S256]\n    deviceCode:\n      deviceAuthorizationUrl: https://app.trychamp.co/api/oauth2/device_authorization\n      tokenUrl: https://app.trychamp.co/api/oauth2/token\n  refresh_token: true\n  dynamic_client_registration: https://app.trychamp.co/api/oauth2/register\n\
  \  token_endpoint_auth_methods: [none]\n  introspection_endpoint: https://app.trychamp.co/api/oauth2/introspect\n  revocation_endpoint: https://app.trychamp.co/api/oauth2/revoke\n  scopes: [mcp:read, mcp:write, mcp:admin, openid, email]\nnote: Endpoints are recorded as advertised in the discovery documents; none of the token, registration, userinfo or introspection endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/trychamp-co/authentication/trychamp-co-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI SDR
- Sales
- Sales Automation
- Outbound Email
- Lead Generation
- Artificial Intelligence
- MCP
---
