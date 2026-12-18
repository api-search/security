---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Empirical Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Empirical Health declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Empirical Health
provider_slug: empirical-health
scheme_count: 1
schemes:
- authorization_path: /authorize
  bearer: Authorization header
  client_registration: coordinated with Empirical
  discovery:
    authorization_server_metadata: /.well-known/oauth-authorization-server
    protected_resource_metadata: /.well-known/oauth-protected-resource/api/commerce/mcp
  dynamic_client_registration: false
  flow: authorizationCode
  lifetimes:
    access_token: one hour
    approval_request: ten minutes
    authorization_code: two minutes, single use
  name: OAuth 2.0 authorization code with PKCE
  pkce: S256
  refresh_tokens: false
  resource: '{origin}/api/commerce/mcp'
  revocation_path: /revoke
  scopes:
  - commerce:read
  - commerce:write
  token_path: /token
  type: oauth2
slug: empirical-health-authentication
source_filename: empirical-health-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://github.com/EmpiricalHealth/EmpiricalMcp/blob/main/docs/authorization.md\ndocs: https://github.com/EmpiricalHealth/EmpiricalMcp/blob/main/docs/authorization.md\napi: Empirical MCP (Commerce Preview)\nschemes:\n- type: oauth2\n  name: OAuth 2.0 authorization code with PKCE\n  flow: authorizationCode\n  pkce: S256\n  authorization_path: /authorize\n  token_path: /token\n  revocation_path: /revoke\n  resource: '{origin}/api/commerce/mcp'\n  bearer: Authorization header\n  scopes: [commerce:read, commerce:write]\n  discovery:\n    protected_resource_metadata: /.well-known/oauth-protected-resource/api/commerce/mcp\n    authorization_server_metadata: /.well-known/oauth-authorization-server\n  lifetimes:\n    approval_request: ten minutes\n    authorization_code: two minutes, single use\n    access_token: one hour\n  refresh_tokens: false\n  dynamic_client_registration: false\n  client_registration: coordinated with Empirical\n\
  note: Paths resolve against an enabled origin supplied by Empirical; the docs publish no public host. \"General Empirical app tokens are not supported by this interface.\" An unauthenticated MCP request returns HTTP 401 with a WWW-Authenticate header pointing to the protected resource metadata. Nothing was called; this is read from the docs.\n"
source_yaml_url: https://artifacts.apis.io/empirical-health/authentication/empirical-health-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Heart Health
- Preventive Care
- Blood Testing
- Biomarkers
- Digital Health
- MCP
---
