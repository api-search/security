---
anonymous_access: false
api_key_in: []
api_specs:
- filename: parrotapp-com-openapi-generated.yml
  format: yaml
  label: Parrot Learner API
  slug: parrot-learner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrotapp-com/openapi/_ae-authored/parrotapp-com-openapi-generated.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Parrot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parrot secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Parrot
provider_slug: parrotapp-com
scheme_count: 1
schemes:
- authorization_response_iss: RFC 9207
  authorize_url: https://prod.parrotapp.com/oauth/authorize
  discovery:
    authorization_server_metadata: https://prod.parrotapp.com/.well-known/oauth-authorization-server
    protected_resource_metadata: https://prod.parrotapp.com/.well-known/oauth-protected-resource/mcp
    www_authenticate: Bearer resource_metadata="https://prod.parrotapp.com/.well-known/oauth-protected-resource/mcp" (observed on an unauthenticated POST /mcp, 401)
  flows:
    authorizationCode:
      authorizationUrl: https://prod.parrotapp.com/oauth/authorize
      refreshUrl: https://prod.parrotapp.com/oauth/token
      scopes:
        learner:read: level, streak, word lists
        learner:write: save words, record practice
      tokenUrl: https://prod.parrotapp.com/oauth/token
  issuer: https://prod.parrotapp.com
  name: parrotOAuth
  pkce: S256 only
  registration:
  - Client ID Metadata Documents (client_id is an HTTPS URL to the client metadata)
  - Dynamic Client Registration (RFC 7591) at https://prod.parrotapp.com/oauth/register
  - built-in public client ID parrot-mcp-local for loopback redirects
  revocation: https://prod.parrotapp.com/oauth/revoke (RFC 7009)
  scopes:
  - learner:read
  - learner:write
  sources:
  - https://www.parrotapp.com/ai-connector
  - https://prod.parrotapp.com/.well-known/oauth-authorization-server
  token_lifetimes:
    access_token: Access tokens last 1 hour.
    refresh_token: Refresh tokens last 90 days and rotate on every use.
  token_url: https://prod.parrotapp.com/oauth/token
  type: oauth2
slug: parrotapp-com-authentication
source_filename: parrotapp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://www.parrotapp.com/ai-connector\n- https://prod.parrotapp.com/.well-known/oauth-authorization-server\n- https://prod.parrotapp.com/.well-known/oauth-protected-resource/mcp\ndocs: https://www.parrotapp.com/ai-connector\nsummary:\n  types:\n  - oauth2\n  note: 'OAuth 2.1 authorization code flow with PKCE (S256 only); the same tokens work for the MCP server and the HTTP API. Bearer token in the Authorization header (bearer_methods_supported: header).'\nschemes:\n- name: parrotOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://prod.parrotapp.com/oauth/authorize\n      tokenUrl: https://prod.parrotapp.com/oauth/token\n      refreshUrl: https://prod.parrotapp.com/oauth/token\n      scopes:\n        learner:read: level, streak, word lists\n        learner:write: save words, record practice\n  pkce: S256 only\n  registration:\n  - Client ID Metadata Documents (client_id is an HTTPS URL\
  \ to the client metadata)\n  - Dynamic Client Registration (RFC 7591) at https://prod.parrotapp.com/oauth/register\n  - built-in public client ID parrot-mcp-local for loopback redirects\n  token_lifetimes:\n    access_token: Access tokens last 1 hour.\n    refresh_token: Refresh tokens last 90 days and rotate on every use.\n  revocation: https://prod.parrotapp.com/oauth/revoke (RFC 7009)\n  issuer: https://prod.parrotapp.com\n  authorization_response_iss: RFC 9207\n  discovery:\n    authorization_server_metadata: https://prod.parrotapp.com/.well-known/oauth-authorization-server\n    protected_resource_metadata: https://prod.parrotapp.com/.well-known/oauth-protected-resource/mcp\n    www_authenticate: Bearer resource_metadata=\"https://prod.parrotapp.com/.well-known/oauth-protected-resource/mcp\" (observed on an unauthenticated POST /mcp, 401)\n  sources:\n  - https://www.parrotapp.com/ai-connector\n  - https://prod.parrotapp.com/.well-known/oauth-authorization-server\n  authorize_url:\
  \ https://prod.parrotapp.com/oauth/authorize\n  token_url: https://prod.parrotapp.com/oauth/token\n  scopes:\n  - learner:read\n  - learner:write\n"
source_yaml_url: https://artifacts.apis.io/parrotapp-com/authentication/parrotapp-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Language Learning
- Education
- Consumer App
- MCP
- OAuth
- Spanish
- Artificial Intelligence
---
