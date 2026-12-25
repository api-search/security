---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Skypher Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skypher declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Skypher
provider_slug: skypher
scheme_count: 1
schemes:
- applies_to: https://api.skypher.co/mcp
  bearer_methods:
  - header
  client_authentication: none
  dynamic_client_registration: https://auth.skypher.co/api/v1/oauth/register
  evidence:
  - status: 200
    url: https://api.skypher.co/.well-known/oauth-protected-resource
  - status: 200
    url: https://api.skypher.co/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://auth.skypher.co/api/v1/oauth/authorize
      refreshUrl: https://auth.skypher.co/api/v1/oauth/token
      scopes:
        offline_access: Refresh-token access (only scope advertised)
      tokenUrl: https://auth.skypher.co/api/v1/oauth/token
  name: oauth2
  pkce: S256
  type: oauth2
slug: skypher-authentication
source_filename: skypher-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://api.skypher.co/.well-known/oauth-authorization-server\nsummary: The undocumented MCP endpoint https://api.skypher.co/mcp uses OAuth 2.0 bearer tokens (header only). Its own protected-resource document (RFC 9728) names authorization server https://api.skypher.co. That server's metadata (RFC 8414) advertises the authorization-code grant with PKCE S256, refresh tokens, public clients (token_endpoint_auth_methods_supported none), dynamic client registration, and the single scope offline_access. Skypher publishes no developer auth docs. These values come from the two discovery documents, read with GET. No auth, token or registration endpoint was called.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://api.skypher.co/mcp\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://auth.skypher.co/api/v1/oauth/authorize\n      tokenUrl: https://auth.skypher.co/api/v1/oauth/token\n\
  \      refreshUrl: https://auth.skypher.co/api/v1/oauth/token\n      scopes:\n        offline_access: Refresh-token access (only scope advertised)\n  pkce: S256\n  client_authentication: none\n  dynamic_client_registration: https://auth.skypher.co/api/v1/oauth/register\n  evidence:\n  - url: https://api.skypher.co/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://api.skypher.co/.well-known/oauth-authorization-server\n    status: 200\ndocs: null\n"
source_yaml_url: https://artifacts.apis.io/skypher/authentication/skypher-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security Questionnaires
- RFP Automation
- Due Diligence Questionnaires
- Trust Center
- Compliance
- Artificial Intelligence
- AI Agents
---
