---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Modus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Modus declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Modus
provider_slug: himodus-com
scheme_count: 1
schemes:
- authorization_server_metadata: /.well-known/oauth-authorization-server
  client_registration:
  - Client ID Metadata Documents (preferred)
  - Dynamic Client Registration at /oauth/register (RFC 7591)
  - pre-registered client ID on request
  discovery: WWW-Authenticate header on a 401 response
  flows:
  - authorizationCode
  name: oauth2
  notes: The user signs in with their Modus username and password. Owner/admin accounts can connect; staff accounts can't by default. Connector tokens can't be used against the Modus app, and app sessions can't be used on the connector. The endpoints above were read from the docs, not called.
  pkce: required
  pkce_methods:
  - S256
  protected_resource_metadata: https://connect.himodus.com/.well-known/oauth-protected-resource/mcp
  scopes:
  - modus.read
  - modus.act
  step_up: HTTP 403 insufficient_scope
  tokens:
    access_token_lifetime: 1 hour
    grant_max_lifetime: 90 days after sign-in
    refresh_token_lifetime: 30 days, rotate on every use; a reused refresh token revokes the whole grant
    revocation: /oauth/revoke (RFC 7009)
    type: opaque bearer, bound to the MCP resource (RFC 8707)
  type: oauth2
  version: OAuth 2.1
slug: himodus-com-authentication
source_filename: himodus-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://ai.himodus.com/docs/mcp-connector\ndocs: https://ai.himodus.com/docs/mcp-connector\napi: Modus MCP Connector\nschemes:\n- name: oauth2\n  type: oauth2\n  version: OAuth 2.1\n  flows:\n  - authorizationCode\n  pkce: required\n  pkce_methods: [S256]\n  discovery: WWW-Authenticate header on a 401 response\n  protected_resource_metadata: https://connect.himodus.com/.well-known/oauth-protected-resource/mcp\n  authorization_server_metadata: /.well-known/oauth-authorization-server\n  client_registration:\n  - Client ID Metadata Documents (preferred)\n  - Dynamic Client Registration at /oauth/register (RFC 7591)\n  - pre-registered client ID on request\n  tokens:\n    type: opaque bearer, bound to the MCP resource (RFC 8707)\n    access_token_lifetime: 1 hour\n    refresh_token_lifetime: 30 days, rotate on every use; a reused refresh token revokes the whole grant\n    grant_max_lifetime: 90 days after sign-in\n    revocation:\
  \ /oauth/revoke (RFC 7009)\n  scopes: [modus.read, modus.act]\n  step_up: HTTP 403 insufficient_scope\n  notes: >-\n    The user signs in with their Modus username and password. Owner/admin accounts can connect;\n    staff accounts can't by default. Connector tokens can't be used against the Modus app, and app\n    sessions can't be used on the connector. The endpoints above were read from the docs, not called.\n"
source_yaml_url: https://artifacts.apis.io/himodus-com/authentication/himodus-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Sales Automation
- Lead Management
- Small Business
- Fitness
- Wellness
- MCP
---
