---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: LiveStreamPusher.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: LiveStreamPusher.com declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: LiveStreamPusher.com
provider_slug: livestreampusher-com
scheme_count: 1
schemes:
- authorization_endpoint: https://livestreampusher.com/api/auth/mcp/authorize
  bearer_methods:
  - header
  description: The hosted MCP server at https://livestreampusher.com/mcp is an OAuth-protected resource. The first assistant tool call opens an OAuth 2.0 authorization-code sign-in page with PKCE; a refresh token keeps the session open and jobs then spend the user's own account credits. OpenID Connect claims (sub, email, email_verified, name) are returned on the id token.
  dynamic_client_registration: true
  evidence: oauth-protected-resource metadata resolves to https://livestreampusher.com/mcp with authorization_servers=[https://livestreampusher.com]; mcp-server docs say "The first tool call opens a sign-in page (OAuth); jobs then spend your own account credits."
  grant_types:
  - authorization_code
  - refresh_token
  id_token_signing_alg_values:
  - RS256
  issuer: https://livestreampusher.com
  jwks_uri: https://livestreampusher.com/api/auth/mcp/jwks
  name: MCP OAuth 2.0 / OpenID Connect
  pkce:
    methods:
    - S256
    required: true
  registration_endpoint: https://livestreampusher.com/api/auth/mcp/register
  response_types:
  - code
  revocation_endpoint: https://livestreampusher.com/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://livestreampusher.com/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
  userinfo_endpoint: https://livestreampusher.com/api/auth/mcp/userinfo
slug: livestreampusher-com-authentication
source_filename: livestreampusher-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://livestreampusher.com/mcp-server\n- https://livestreampusher.com/.well-known/oauth-protected-resource\n- https://livestreampusher.com/.well-known/oauth-authorization-server\ndocs: https://livestreampusher.com/mcp-server\nschemes:\n- type: oauth2\n  name: MCP OAuth 2.0 / OpenID Connect\n  issuer: https://livestreampusher.com\n  authorization_endpoint: https://livestreampusher.com/api/auth/mcp/authorize\n  token_endpoint: https://livestreampusher.com/api/auth/mcp/token\n  userinfo_endpoint: https://livestreampusher.com/api/auth/mcp/userinfo\n  jwks_uri: https://livestreampusher.com/api/auth/mcp/jwks\n  registration_endpoint: https://livestreampusher.com/api/auth/mcp/register\n  revocation_endpoint: https://livestreampusher.com/api/auth/mcp/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  response_types:\n  - code\n  pkce:\n    required: true\n    methods:\n    - S256\n  bearer_methods:\n  - header\n\
  \  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  id_token_signing_alg_values:\n  - RS256\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  dynamic_client_registration: true\n  description: The hosted MCP server at https://livestreampusher.com/mcp is an OAuth-protected\n    resource. The first assistant tool call opens an OAuth 2.0 authorization-code\n    sign-in page with PKCE; a refresh token keeps the session open and jobs then spend\n    the user's own account credits. OpenID Connect claims (sub, email, email_verified,\n    name) are returned on the id token.\n  evidence: 'oauth-protected-resource metadata resolves to https://livestreampusher.com/mcp\n    with authorization_servers=[https://livestreampusher.com]; mcp-server docs say\n    \"The first tool call opens a sign-in page (OAuth); jobs then spend your own account\n    credits.\"'\nnotes: Authentication is required only for the hosted MCP server and for the signed-in\n\
  \  web app. The free in-browser planner tools (multistream planner, bandwidth calculator,\n  settings check, schedule maker) need no account and send nothing to the service.\n"
source_yaml_url: https://artifacts.apis.io/livestreampusher-com/authentication/livestreampusher-com-authentication.yml
summary_line: 1 scheme
tags:
- Live Streaming
- OBS
- Multistream
- RTMP
- Simulcasting
- AI Captions
- Video
- Clips
- VOD
- MCP
---
