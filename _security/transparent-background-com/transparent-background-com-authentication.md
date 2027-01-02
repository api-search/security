---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Transparent-Background.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: Transparent-Background.com declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Transparent-Background.com
provider_slug: transparent-background-com
scheme_count: 1
schemes:
- applies_to: https://transparent-background.com/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://transparent-background.com/api/auth/mcp/authorize
      refreshUrl: https://transparent-background.com/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://transparent-background.com/api/auth/mcp/token
  name: mcpOAuth
  openid_connect: true
  pkce: S256
  registration_endpoint: https://transparent-background.com/api/auth/mcp/register
  revocation_endpoint: https://transparent-background.com/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: transparent-background-com-authentication
source_filename: transparent-background-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://transparent-background.com/mcp-server\n- https://transparent-background.com/.well-known/oauth-authorization-server\n- https://transparent-background.com/.well-known/oauth-protected-resource\ndocs: https://transparent-background.com/mcp-server\nsummary: The only programmatic surface is the remote MCP server, protected by OAuth 2.1 (authorization code + PKCE S256, consent screen). Clients register via a Client ID Metadata Document or dynamic client registration; tokens are audience-bound to https://transparent-background.com/mcp, refresh automatically and can be revoked under Settings -> Connected apps.\nschemes:\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://transparent-background.com/mcp\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://transparent-background.com/api/auth/mcp/authorize\n      tokenUrl: https://transparent-background.com/api/auth/mcp/token\n \
  \     refreshUrl: https://transparent-background.com/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  registration_endpoint: https://transparent-background.com/api/auth/mcp/register\n  revocation_endpoint: https://transparent-background.com/api/auth/mcp/revoke\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  client_id_metadata_document_supported: true\n  openid_connect: true\n"
source_yaml_url: https://artifacts.apis.io/transparent-background-com/authentication/transparent-background-com-authentication.yml
summary_line: 1 scheme
tags:
- Image Processing
- Background Removal
- Transparency
- MCP
- Artificial Intelligence
- Image Editing
- OAuth 2.1
---
