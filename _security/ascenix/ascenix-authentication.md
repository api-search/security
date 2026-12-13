---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Ascenix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ascenix declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ascenix
provider_slug: ascenix
scheme_count: 1
schemes:
- applies_to: https://dashboard.ascenix.co/mcp
  authorization_endpoint: https://dashboard.ascenix.co/api/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  id_token_signing_alg:
  - RS256
  issuer: https://dashboard.ascenix.co
  jwks_uri: https://dashboard.ascenix.co/.well-known/jwks.json
  name: dashboardOAuth
  openid_connect: true
  pkce:
  - S256
  registration_endpoint: https://dashboard.ascenix.co/api/oauth/register
  revocation_endpoint: https://dashboard.ascenix.co/api/oauth/revoke
  scopes:
  - dashboard.read
  - dashboard.write
  - openid
  - email
  - profile
  token_endpoint: https://dashboard.ascenix.co/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: ascenix-authentication
source_filename: ascenix-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://dashboard.ascenix.co/.well-known/oauth-authorization-server\nsummary: >-\n  The Ascenix dashboard MCP server is protected by OAuth 2.0 authorization code with PKCE (S256), issued by\n  Ascenix's own authorization server at dashboard.ascenix.co, which advertises dynamic client registration and\n  public clients (token_endpoint_auth_methods_supported: none). Bearer tokens are sent in the Authorization header.\nschemes:\n- name: dashboardOAuth\n  type: oauth2\n  flow: authorizationCode\n  issuer: https://dashboard.ascenix.co\n  authorization_endpoint: https://dashboard.ascenix.co/api/oauth/authorize\n  token_endpoint: https://dashboard.ascenix.co/api/oauth/token\n  registration_endpoint: https://dashboard.ascenix.co/api/oauth/register\n  revocation_endpoint: https://dashboard.ascenix.co/api/oauth/revoke\n  jwks_uri: https://dashboard.ascenix.co/.well-known/jwks.json\n  pkce: [S256]\n  grant_types: [authorization_code, refresh_token]\n\
  \  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  openid_connect: true\n  id_token_signing_alg: [RS256]\n  scopes: [dashboard.read, dashboard.write, openid, email, profile]\n  applies_to: https://dashboard.ascenix.co/mcp\ndocs: https://dashboard.ascenix.co/settings\n"
source_yaml_url: https://artifacts.apis.io/ascenix/authentication/ascenix-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Senior Care
- Long-Term Care
- Healthcare
- Compliance
- Electronic Health Records
- MCP
- Artificial Intelligence
---
