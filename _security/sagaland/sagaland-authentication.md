---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Sagaland Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sagaland declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sagaland
provider_slug: sagaland
scheme_count: 1
schemes:
- applies_to: https://sagaland.ai/mcp
  authorization_endpoint: https://nimbxxlsvodaydrxlxqx.supabase.co/auth/v1/oauth/authorize
  bearer_methods_supported:
  - header
  code_challenge_methods_supported:
  - S256
  - plain
  evidence:
  - status: 200
    url: https://sagaland.ai/.well-known/oauth-protected-resource/mcp
  - status: 200
    url: https://nimbxxlsvodaydrxlxqx.supabase.co/.well-known/oauth-authorization-server/auth/v1
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://nimbxxlsvodaydrxlxqx.supabase.co/auth/v1
  name: oauth2
  registration_endpoint: https://nimbxxlsvodaydrxlxqx.supabase.co/auth/v1/oauth/clients/register
  scopes_supported:
  - openid
  - profile
  - email
  - phone
  - offline_access
  token_endpoint: https://nimbxxlsvodaydrxlxqx.supabase.co/auth/v1/oauth/token
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: sagaland-authentication
source_filename: sagaland-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://sagaland.ai/.well-known/oauth-protected-resource/mcp\nsummary: Sagaland's only public machine surface, its remote MCP server, is an OAuth 2.0 protected resource (RFC 9728 metadata) whose authorization server is a Supabase Auth project offering authorization-code + PKCE and dynamic client registration. End users sign in to the app with Apple, Google or email; the business console (console.sagaland.ai) uses an emailed sign-in link.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://sagaland.ai/mcp\n  bearer_methods_supported:\n  - header\n  issuer: https://nimbxxlsvodaydrxlxqx.supabase.co/auth/v1\n  authorization_endpoint: https://nimbxxlsvodaydrxlxqx.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://nimbxxlsvodaydrxlxqx.supabase.co/auth/v1/oauth/token\n  registration_endpoint: https://nimbxxlsvodaydrxlxqx.supabase.co/auth/v1/oauth/clients/register\n  grant_types_supported:\n  - authorization_code\n\
  \  - refresh_token\n  code_challenge_methods_supported:\n  - S256\n  - plain\n  token_endpoint_auth_methods_supported:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  scopes_supported:\n  - openid\n  - profile\n  - email\n  - phone\n  - offline_access\n  evidence:\n  - url: https://sagaland.ai/.well-known/oauth-protected-resource/mcp\n    status: 200\n  - url: https://nimbxxlsvodaydrxlxqx.supabase.co/.well-known/oauth-authorization-server/auth/v1\n    status: 200\ndocs: null\n"
source_yaml_url: https://artifacts.apis.io/sagaland/authentication/sagaland-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Interactive Fiction
- Artificial Intelligence
- Storytelling
- MCP
- Consumer
- Games
---
