---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Audun Authentication
name_suffix: Authentication
oauth_flows: []
overview: Audun declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Audun
provider_slug: audun
scheme_count: 1
schemes:
- dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://audun.app/oauth/authorize
      refreshUrl: https://audun.app/oauth/token
      scopes:
        creditor_mcp.read: Read access for the creditor MCP server (description not published; name only)
        offline_access: Refresh token issuance
      tokenUrl: https://audun.app/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://audun.app
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://audun.app/oauth/register
  response_types:
  - code
  revocation_endpoint: https://audun.app/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: audun-authentication
source_filename: audun-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://audun.app/.well-known/oauth-authorization-server\nnote: No OpenAPI or public auth documentation is published. This profile is read from the OAuth 2.0\n  authorization-server metadata (RFC 8414) audun.app publishes (HTTP 200, application/json). The\n  metadata scopes (creditor_mcp.read) indicate it serves the creditor MCP server. No endpoint listed\n  here was called by this run. The Claims API's auth scheme is undocumented publicly; paths under\n  https://audun.app/api/ were previously recorded answering 401 missing_authorization_header.\nschemes:\n- name: oauth2\n  type: oauth2\n  issuer: https://audun.app\n  flows:\n    authorizationCode:\n      authorizationUrl: https://audun.app/oauth/authorize\n      tokenUrl: https://audun.app/oauth/token\n      refreshUrl: https://audun.app/oauth/token\n      scopes:\n        creditor_mcp.read: Read access for the creditor MCP server (description not published; name only)\n   \
  \     offline_access: Refresh token issuance\n  revocation_endpoint: https://audun.app/oauth/revoke\n  registration_endpoint: https://audun.app/oauth/register\n  dynamic_client_registration: true\n  pkce: [S256]\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  response_types: [code]\n"
source_yaml_url: https://artifacts.apis.io/audun/authentication/audun-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Debt Collection
- Fintech
- Finance
- Artificial Intelligence
- AI Agents
- Norway
---
