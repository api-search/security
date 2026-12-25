---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Estimay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Estimay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Estimay
provider_slug: estimay-io
scheme_count: 1
schemes:
- applies_to: https://estimay.io/api/mcp
  client_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  connection_expiry: A connection unused for 30 days is deleted.
  discovery:
    authorization_server_metadata: https://estimay.io/.well-known/oauth-authorization-server
    protected_resource_metadata: https://estimay.io/.well-known/oauth-protected-resource/api/mcp
  dynamic_client_registration: RFC 7591; redirect_uris https, http to localhost or 127.0.0.1, or an app's own scheme
  flows:
    authorizationCode:
      authorizationUrl: https://estimay.io/api/oauth/authorize
      pkce: S256 only
      registrationUrl: https://estimay.io/api/oauth/register
      scopes:
        rooms:read: Reading the rooms the person is in, with the READ tools.
        rooms:write: Every tool. Asked for by default.
      tokenUrl: https://estimay.io/api/oauth/token
  header: 'Authorization: Bearer <access_token>'
  name: oauth2
  token_lifetime: access token one hour; refresh tokens rotate on every refresh
  type: oauth2
  unauthenticated_response: 401 with a WWW-Authenticate header pointing to the protected resource metadata
slug: estimay-io-authentication
source_filename: estimay-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://estimay.io/developers\ndocs: https://estimay.io/developers\nnote: Applies to the MCP server only; there is no public REST API (a token-based API with an OpenAPI spec is on the roadmap). Estimay has no accounts or API keys; the authorization server binds each connection to a browser's guest identity.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://estimay.io/api/mcp\n  header: 'Authorization: Bearer <access_token>'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://estimay.io/api/oauth/authorize\n      tokenUrl: https://estimay.io/api/oauth/token\n      registrationUrl: https://estimay.io/api/oauth/register\n      pkce: S256 only\n      scopes:\n        rooms:read: Reading the rooms the person is in, with the READ tools.\n        rooms:write: Every tool. Asked for by default.\n  discovery:\n    protected_resource_metadata: https://estimay.io/.well-known/oauth-protected-resource/api/mcp\n\
  \    authorization_server_metadata: https://estimay.io/.well-known/oauth-authorization-server\n  dynamic_client_registration: RFC 7591; redirect_uris https, http to localhost or 127.0.0.1, or an app's own scheme\n  client_auth_methods: [none, client_secret_post, client_secret_basic]\n  token_lifetime: access token one hour; refresh tokens rotate on every refresh\n  unauthenticated_response: 401 with a WWW-Authenticate header pointing to the protected resource metadata\n  connection_expiry: A connection unused for 30 days is deleted.\n"
source_yaml_url: https://artifacts.apis.io/estimay-io/authentication/estimay-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Planning Poker
- Scrum
- Agile
- Estimation
- Project Management
- MCP
- AI Agents
- Jira
---
