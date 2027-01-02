---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Hoplaa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hoplaa declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hoplaa
provider_slug: hoplaa-io
scheme_count: 1
schemes:
- applies_to: https://hoplaa.io/mcp
  authorization_endpoint: https://vjfyxuyiizzobgxwyuag.supabase.co/auth/v1/oauth/authorize
  bearer_methods_supported:
  - header
  code_challenge_methods_supported:
  - S256
  - plain
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://vjfyxuyiizzobgxwyuag.supabase.co/auth/v1
  name: oauth2
  note: Endpoint values are read from the authorization server's published RFC 8414 metadata; none of the endpoints were called.
  registration_endpoint: https://vjfyxuyiizzobgxwyuag.supabase.co/auth/v1/oauth/clients/register
  resource_metadata: https://hoplaa.io/.well-known/oauth-protected-resource
  scopes_supported:
  - openid
  - profile
  - email
  - phone
  - offline_access
  token_endpoint: https://vjfyxuyiizzobgxwyuag.supabase.co/auth/v1/oauth/token
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: hoplaa-io-authentication
source_filename: hoplaa-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://hoplaa.io/.well-known/oauth-protected-resource\n- https://vjfyxuyiizzobgxwyuag.supabase.co/.well-known/oauth-authorization-server/auth/v1\n- https://hoplaa.io/mcp\nsummary: The Hoplaa MCP server (https://hoplaa.io/mcp) is an OAuth 2.0 protected resource. An anonymous request returns 401 with a WWW-Authenticate Bearer challenge naming its RFC 9728 protected-resource metadata, which names a Supabase Auth authorization server (Hoplaa's privacy policy states the app is hosted on Lovable Cloud on Supabase infrastructure). The authorization server supports the authorization_code and refresh_token grants, PKCE (S256, plain), public clients (token_endpoint_auth_method none) and dynamic client registration.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://hoplaa.io/mcp\n  bearer_methods_supported:\n  - header\n  resource_metadata: https://hoplaa.io/.well-known/oauth-protected-resource\n  issuer: https://vjfyxuyiizzobgxwyuag.supabase.co/auth/v1\n\
  \  authorization_endpoint: https://vjfyxuyiizzobgxwyuag.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://vjfyxuyiizzobgxwyuag.supabase.co/auth/v1/oauth/token\n  registration_endpoint: https://vjfyxuyiizzobgxwyuag.supabase.co/auth/v1/oauth/clients/register\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  code_challenge_methods_supported:\n  - S256\n  - plain\n  token_endpoint_auth_methods_supported:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  scopes_supported:\n  - openid\n  - profile\n  - email\n  - phone\n  - offline_access\n  note: Endpoint values are read from the authorization server's published RFC 8414 metadata; none of the endpoints were called.\ndocs: https://hoplaa.io/securite\n"
source_yaml_url: https://artifacts.apis.io/hoplaa-io/authentication/hoplaa-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Meal Planning
- Groceries
- Food
- Consumer
- MCP
- Belgium
---
