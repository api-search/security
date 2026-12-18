---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GovernGPT Authentication
name_suffix: Authentication
oauth_flows: []
overview: GovernGPT declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: GovernGPT
provider_slug: governgpt
scheme_count: 1
schemes:
- base_urls:
  - https://mcp.api.governgpt.com
  - https://mcp.api.eu.governgpt.com
  bearer_header: 'Authorization: Bearer <access_token>'
  dynamic_client_registration: true
  endpoints:
    authorization: /authorize
    authorization_server_metadata: /.well-known/oauth-authorization-server
    protected_resource_metadata: /.well-known/oauth-protected-resource/mcp
    registration: /register
    token: /token
  flows:
  - authorizationCode
  name: oauth2
  note: Endpoint list quoted from the docs; none of these endpoints were called by this pass.
  pkce: required
  scopes:
  - search:org_data
  static_api_keys: false
  token_validation:
  - Scope includes search:org_data (the only scope supported; other scopes are rejected with 400 invalid_request)
  - Audience (aud) matches the exact regional MCP server URL
  - Issuer (iss) matches GovernGPT's authentication service
  - Contains user (sub), organization (org_id), client ID and an unexpired exp
  - HTTPS required on all production endpoints
  type: oauth2
  version: '2.1'
slug: governgpt-authentication
source_filename: governgpt-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.governgpt.com/authentication\ndocs: https://docs.governgpt.com/authentication\nsummary: The GovernGPT MCP server uses OAuth 2.1 with PKCE and Dynamic Client Registration. Every tool call requires a bearer access token scoped to the user, the organization and the regional MCP server. No static API keys are provisioned.\nschemes:\n- name: oauth2\n  type: oauth2\n  version: '2.1'\n  flows: [authorizationCode]\n  pkce: required\n  dynamic_client_registration: true\n  bearer_header: 'Authorization: Bearer <access_token>'\n  scopes: [search:org_data]\n  endpoints:\n    authorization: /authorize\n    token: /token\n    registration: /register\n    protected_resource_metadata: /.well-known/oauth-protected-resource/mcp\n    authorization_server_metadata: /.well-known/oauth-authorization-server\n  base_urls:\n  - https://mcp.api.governgpt.com\n  - https://mcp.api.eu.governgpt.com\n  token_validation:\n  - Scope includes\
  \ search:org_data (the only scope supported; other scopes are rejected with 400 invalid_request)\n  - Audience (aud) matches the exact regional MCP server URL\n  - Issuer (iss) matches GovernGPT's authentication service\n  - Contains user (sub), organization (org_id), client ID and an unexpired exp\n  - HTTPS required on all production endpoints\n  static_api_keys: false\n  note: Endpoint list quoted from the docs; none of these endpoints were called by this pass.\n"
source_yaml_url: https://artifacts.apis.io/governgpt/authentication/governgpt-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Due Diligence
- RFP
- Investor Relations
- Asset Management
- Fundraising
- MCP
---
