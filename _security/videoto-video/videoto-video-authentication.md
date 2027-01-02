---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VideoTo.video Authentication
name_suffix: Authentication
oauth_flows: []
overview: VideoTo.video declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VideoTo.video
provider_slug: videoto-video
scheme_count: 2
schemes:
- applies_to: https://videoto.video/mcp
  authorization_endpoint: https://videoto.video/api/auth/mcp/authorize
  discovery: https://videoto.video/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://videoto.video/.well-known/oauth-protected-resource
  registration_endpoint: https://videoto.video/api/auth/mcp/register
  revocation_endpoint: https://videoto.video/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://videoto.video/api/auth/mcp/token
  token_lifetime: Access tokens last an hour and refresh on their own for 30 days.
  type: oauth2
- applies_to: https://videoto.video/mcp
  header: Authorization
  in: header
  key_prefix: sk_
  name: api-key
  note: Keys work on plans that include API access; others get a 403.
  scheme: bearer
  type: http
slug: videoto-video-authentication
source_filename: videoto-video-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://videoto.video/connect\ndocs: https://videoto.video/connect\nsummary: The MCP server accepts OAuth 2.0 authorization-code sign-in (PKCE S256, dynamic client registration, refresh tokens) against videoto.video, or a Bearer API key (sk_ prefix) created under Settings -> API keys on plans that include API access.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_endpoint: https://videoto.video/api/auth/mcp/authorize\n  token_endpoint: https://videoto.video/api/auth/mcp/token\n  registration_endpoint: https://videoto.video/api/auth/mcp/register\n  revocation_endpoint: https://videoto.video/api/auth/mcp/revoke\n  pkce: S256\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  discovery: https://videoto.video/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://videoto.video/.well-known/oauth-protected-resource\n  token_lifetime:\
  \ Access tokens last an hour and refresh on their own for 30 days.\n  applies_to: https://videoto.video/mcp\n- name: api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: sk_\n  note: Keys work on plans that include API access; others get a 403.\n  applies_to: https://videoto.video/mcp\n"
source_yaml_url: https://artifacts.apis.io/videoto-video/authentication/videoto-video-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video Generation
- Generative AI
- Artificial Intelligence
- Video Editing
- Image Generation
- MCP
---
