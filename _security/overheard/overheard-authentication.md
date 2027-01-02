---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Overheard Authentication
name_suffix: Authentication
oauth_flows: []
overview: Overheard declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Overheard
provider_slug: overheard
scheme_count: 1
schemes:
- applies_to: https://app.withoverheard.com/api/mcp
  authorization_endpoint: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/oauth/authorize
  bearer_methods_supported:
  - header
  code_challenge_methods_supported:
  - S256
  - plain
  evidence:
  - status: 200
    url: https://app.withoverheard.com/.well-known/oauth-protected-resource
  - status: 200
    url: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/.well-known/oauth-authorization-server
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1
  jwks_uri: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/.well-known/jwks.json
  name: overheard-oauth2
  registration_endpoint: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/oauth/clients/register
  token_endpoint: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/oauth/token
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: overheard-authentication
source_filename: overheard-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/.well-known/oauth-authorization-server\nsummary: >-\n  Overheard's MCP endpoint (https://app.withoverheard.com/api/mcp) is an OAuth 2.0 protected resource.\n  Its protected-resource metadata names a Supabase Auth authorization server; bearer tokens are sent in\n  the Authorization header. Authorization-code grant with PKCE and dynamic client registration are\n  advertised. No public developer documentation of authentication was found.\nschemes:\n- name: overheard-oauth2\n  type: oauth2\n  applies_to: https://app.withoverheard.com/api/mcp\n  bearer_methods_supported:\n  - header\n  issuer: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1\n  authorization_endpoint: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/oauth/token\n  registration_endpoint: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/oauth/clients/register\n\
  \  jwks_uri: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/.well-known/jwks.json\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  code_challenge_methods_supported:\n  - S256\n  - plain\n  token_endpoint_auth_methods_supported:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  evidence:\n  - url: https://app.withoverheard.com/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://ftqfypagvcqgofswmymp.supabase.co/auth/v1/.well-known/oauth-authorization-server\n    status: 200\n"
source_yaml_url: https://artifacts.apis.io/overheard/authentication/overheard-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Customer Research
- User Research
- AI Interviews
- Voice AI
- Market Research
- MCP
---
