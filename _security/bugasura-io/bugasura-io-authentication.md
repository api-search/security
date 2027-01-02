---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bugasura-io-openapi-generated.yml
  format: yaml
  label: Bugasura API
  slug: bugasura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugasura-io/openapi/_ae-authored/bugasura-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Bugasura Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bugasura declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Bugasura
provider_slug: bugasura-io
scheme_count: 3
schemes:
- api: Bugasura API
  description: Send the key in the Authorization header with the Basic scheme. The value is the raw API key, not base64 encoded, and there is no username or password.
  header: Authorization
  in: header
  name: apiKey
  obtain: https://my.bugasura.io/account/userprofile
  scheme: basic
  type: http
- api: Bugasura API
  description: The reference accepts the Bearer scheme with an OAuth access token ("Invalid or expired access token" when the value is not one).
  header: Authorization
  in: header
  name: bearer
  scheme: bearer
  type: http
- api: Bugasura MCP Server
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://mcp.bugasura.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.bugasura.io/authorize
      refreshUrl: https://mcp.bugasura.io/token
      scopes:
        api: Access to the Bugasura API on behalf of the user
      tokenUrl: https://mcp.bugasura.io/token
  name: mcpOAuth
  pkce: S256
  revocation: https://mcp.bugasura.io/revoke
  type: oauth2
slug: bugasura-io-authentication
source_filename: bugasura-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://bugasura.io/api/#authentication\n- https://mcp.bugasura.io/.well-known/oauth-authorization-server\ndocs: https://bugasura.io/api/#authentication\nschemes:\n- name: apiKey\n  type: http\n  scheme: basic\n  in: header\n  header: Authorization\n  api: Bugasura API\n  description: Send the key in the Authorization header with the Basic scheme. The value is the raw API key, not base64 encoded, and there is no username or password.\n  obtain: https://my.bugasura.io/account/userprofile\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  api: Bugasura API\n  description: The reference accepts the Bearer scheme with an OAuth access token (\"Invalid or expired access token\" when the value is not one).\n- name: mcpOAuth\n  type: oauth2\n  api: Bugasura MCP Server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.bugasura.io/authorize\n      tokenUrl: https://mcp.bugasura.io/token\n\
  \      refreshUrl: https://mcp.bugasura.io/token\n      scopes:\n        api: Access to the Bugasura API on behalf of the user\n  pkce: S256\n  dynamic_client_registration: https://mcp.bugasura.io/register\n  revocation: https://mcp.bugasura.io/revoke\n  client_id_metadata_document_supported: true\n"
source_yaml_url: https://artifacts.apis.io/bugasura-io/authentication/bugasura-io-authentication.yml
summary_line: 3 schemes
tags:
- Bug Tracking
- Test Management
- Quality Assurance
- Software Testing
- AI Agents
- MCP
- Requirements Management
- Company
---
