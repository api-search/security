---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpenCut.im Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenCut.im declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OpenCut.im
provider_slug: opencut-im
scheme_count: 1
schemes:
- authorization_response_iss_parameter_supported: true
  authorization_server: https://opencut.im
  bearer_methods:
  - header
  dynamic_client_registration:
    client_id_metadata_document_supported: true
    registration_endpoint: https://opencut.im/api/auth/mcp/register
    supported: true
  flows:
    authorizationCode:
      authorization_url: https://opencut.im/api/auth/mcp/authorize
      refresh_url: https://opencut.im/api/auth/mcp/token
      scopes:
        email: Email claim
        offline_access: Receive a refresh token for long-lived agent access
        openid: OpenID Connect sign-in
        profile: User profile claim
      token_url: https://opencut.im/api/auth/mcp/token
  grant_types:
  - authorization_code
  - refresh_token
  id: oauth2
  id_token_signing_alg_values:
  - RS256
  issuer: https://opencut.im
  jwks_uri: https://opencut.im/api/auth/mcp/jwks
  pkce:
    methods:
    - S256
    required: true
  resource: https://opencut.im/mcp
  response_modes:
  - query
  response_types:
  - code
  revocation_endpoint: https://opencut.im/api/auth/mcp/revoke
  service_documentation: https://opencut.im/mcp-server
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
  userinfo_endpoint: https://opencut.im/api/auth/mcp/userinfo
slug: opencut-im-authentication
source_filename: opencut-im-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://opencut.im/mcp-server\ndocs: https://opencut.im/mcp-server\nwell_known:\n  oauth_authorization_server: https://opencut.im/.well-known/oauth-authorization-server\n  oauth_protected_resource: https://opencut.im/.well-known/oauth-protected-resource\nsummary: |\n  The OpenCut.im MCP server at https://opencut.im/mcp is protected by OAuth 2.0 with PKCE. An\n  OAuth 2.0 Authorization Server is published at https://opencut.im (metadata document at\n  /.well-known/oauth-authorization-server) and the MCP endpoint advertises itself as an\n  OAuth 2.0 Protected Resource at /.well-known/oauth-protected-resource. Human users sign in\n  interactively on first tool call; dynamic client registration is supported for agents.\nschemes:\n- id: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorization_url: https://opencut.im/api/auth/mcp/authorize\n      token_url: https://opencut.im/api/auth/mcp/token\n      refresh_url:\
  \ https://opencut.im/api/auth/mcp/token\n      scopes:\n        openid: OpenID Connect sign-in\n        profile: User profile claim\n        email: Email claim\n        offline_access: Receive a refresh token for long-lived agent access\n  response_types:\n  - code\n  response_modes:\n  - query\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n    required: true\n    methods:\n    - S256\n  bearer_methods:\n  - header\n  resource: https://opencut.im/mcp\n  authorization_server: https://opencut.im\n  issuer: https://opencut.im\n  jwks_uri: https://opencut.im/api/auth/mcp/jwks\n  userinfo_endpoint: https://opencut.im/api/auth/mcp/userinfo\n  revocation_endpoint: https://opencut.im/api/auth/mcp/revoke\n  dynamic_client_registration:\n    supported: true\n    registration_endpoint: https://opencut.im/api/auth/mcp/register\n    client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  id_token_signing_alg_values:\n\
  \  - RS256\n  authorization_response_iss_parameter_supported: true\n  service_documentation: https://opencut.im/mcp-server\nmfa: null\nuser_facing_sign_in:\n  note: |\n    Users sign in through a web page the first time an MCP client calls a tool; jobs then spend\n    credits on the signed-in user's own account.\n  source: https://opencut.im/mcp-server\n"
source_yaml_url: https://artifacts.apis.io/opencut-im/authentication/opencut-im-authentication.yml
summary_line: 1 scheme
tags:
- Video Editing
- Browser-based Video Editor
- Timeline Editor
- AI Captions
- Caption Translation
- Text-to-Speech Voiceover
- MP4 Export
- Silence Remover
- MCP Server
---
