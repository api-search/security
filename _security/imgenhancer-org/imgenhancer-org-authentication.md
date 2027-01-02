---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: ImgEnhancer.org Authentication
name_suffix: Authentication
oauth_flows: []
overview: ImgEnhancer.org declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ImgEnhancer.org
provider_slug: imgenhancer-org
scheme_count: 1
schemes:
- authorization_url: https://imgenhancer.org/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://imgenhancer.org
  jwks_uri: https://imgenhancer.org/api/auth/mcp/jwks
  name: oauth2
  openid_connect: true
  pkce: S256 (required)
  registration_url: https://imgenhancer.org/api/auth/mcp/register
  resource: https://imgenhancer.org/mcp
  revocation_url: https://imgenhancer.org/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_url: https://imgenhancer.org/api/auth/mcp/token
  type: oauth2
  userinfo_url: https://imgenhancer.org/api/auth/mcp/userinfo
slug: imgenhancer-org-authentication
source_filename: imgenhancer-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://imgenhancer.org/.well-known/oauth-protected-resource\n- https://imgenhancer.org/.well-known/oauth-authorization-server\n- https://imgenhancer.org/mcp-server\ndocs: https://imgenhancer.org/mcp-server\nsummary: 'The only machine surface (the remote MCP server) is protected by OAuth 2.1 bearer tokens issued by imgenhancer.org\n  itself: authorization code with PKCE S256, refresh tokens, dynamic client registration or a Client ID Metadata\n  Document, and a per-app consent screen. Tokens are audience-bound to https://imgenhancer.org/mcp.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256 (required)\n  issuer: https://imgenhancer.org\n  authorization_url: https://imgenhancer.org/api/auth/mcp/authorize\n  token_url: https://imgenhancer.org/api/auth/mcp/token\n  revocation_url: https://imgenhancer.org/api/auth/mcp/revoke\n  registration_url: https://imgenhancer.org/api/auth/mcp/register\n\
  \  userinfo_url: https://imgenhancer.org/api/auth/mcp/userinfo\n  jwks_uri: https://imgenhancer.org/api/auth/mcp/jwks\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  bearer_methods:\n  - header\n  openid_connect: true\n  client_id_metadata_document_supported: true\n  resource: https://imgenhancer.org/mcp\n"
source_yaml_url: https://artifacts.apis.io/imgenhancer-org/authentication/imgenhancer-org-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Image Enhancement
- Image Upscaling
- Artificial Intelligence
- Photo Restoration
- MCP
- Image
---
