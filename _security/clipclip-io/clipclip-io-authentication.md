---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: ClipClip Authentication
name_suffix: Authentication
oauth_flows: []
overview: ClipClip declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ClipClip
provider_slug: clipclip-io
scheme_count: 1
schemes:
- applies_to: https://mcp.clipclip.io
  authorization_url: https://mcp.clipclip.io/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: ClipClipOAuth
  pkce: S256
  registration_url: https://mcp.clipclip.io/register
  revocation_url: https://mcp.clipclip.io/revoke
  scopes:
  - clipclip
  - offline_access
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  token_url: https://mcp.clipclip.io/token
  type: oauth2
slug: clipclip-io-authentication
source_filename: clipclip-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.clipclip.io/.well-known/oauth-authorization-server\n- https://mcp.clipclip.io/.well-known/oauth-protected-resource\n- https://raw.githubusercontent.com/clipclip-io/mcp/HEAD/README.md\ndocs: https://clipclip.io/mcp\nsummary: The only programmatic surface is the hosted MCP server, secured with OAuth 2.0 authorization code + PKCE against\n  ClipClip's own authorization server on mcp.clipclip.io; bearer tokens in the Authorization header. No API keys are issued.\nschemes:\n- name: ClipClipOAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://mcp.clipclip.io/authorize\n  token_url: https://mcp.clipclip.io/token\n  registration_url: https://mcp.clipclip.io/register\n  revocation_url: https://mcp.clipclip.io/revoke\n  pkce: S256\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n\
  \  - client_secret_post\n  bearer_methods:\n  - header\n  scopes:\n  - clipclip\n  - offline_access\n  applies_to: https://mcp.clipclip.io\n"
source_yaml_url: https://artifacts.apis.io/clipclip-io/authentication/clipclip-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Roblox
- Game Marketing
- Video
- Advertising
- MCP
- Artificial Intelligence
- Social Media
---
