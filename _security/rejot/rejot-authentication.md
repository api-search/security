---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ReJot Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReJot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ReJot
provider_slug: rejot
scheme_count: 1
schemes:
- applies_to: https://mcp.leyway.com/mcp
  bearer_methods:
  - header
  client_registration: client-id-metadata-document
  dpop_signing_alg_values_supported:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  dynamic_client_registration: false
  flows:
    authorizationCode:
      authorizationUrl: https://leyway.com/api/auth/oauth2/authorize
      pkce: required
      tokenUrl: https://leyway.com/api/auth/oauth2/token
  grant_types_supported:
  - authorization_code
  - client_credentials
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  metadata:
    authorization_server: https://leyway.com/.well-known/oauth-authorization-server
    protected_resource: https://mcp.leyway.com/.well-known/oauth-protected-resource/mcp
    protected_resource_authorization_servers:
    - https://app.leyway.com
  name: leyway-oauth
  type: oauth2
slug: rejot-authentication
source_filename: rejot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://leyway.com/en/docs/mcp\ndocs: https://leyway.com/en/docs/mcp\nsummary: The Leyway MCP server signs agents in with OAuth 2.x authorization code + PKCE; clients identify themselves\n  with Client ID Metadata Documents and Leyway does not register clients dynamically. Tokens are sent as Bearer\n  headers; access can be revoked under Settings -> Authorized applications.\nschemes:\n- name: leyway-oauth\n  type: oauth2\n  applies_to: https://mcp.leyway.com/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://leyway.com/api/auth/oauth2/authorize\n      tokenUrl: https://leyway.com/api/auth/oauth2/token\n      pkce: required\n  grant_types_supported:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  client_registration: client-id-metadata-document\n  dynamic_client_registration: false\n  bearer_methods:\n  - header\n  dpop_signing_alg_values_supported:\
  \ [EdDSA, ES256, ES512, PS256, RS256]\n  metadata:\n    authorization_server: https://leyway.com/.well-known/oauth-authorization-server\n    protected_resource: https://mcp.leyway.com/.well-known/oauth-protected-resource/mcp\n    protected_resource_authorization_servers:\n    - https://app.leyway.com\n"
source_yaml_url: https://artifacts.apis.io/rejot/authentication/rejot-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Automation
- Workflows
- MCP
- Developer Tools
- Database Replication
---
