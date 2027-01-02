---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Ermy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ermy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ermy
provider_slug: ermy-io
scheme_count: 1
schemes:
- applies_to: https://ermy.io/mcp
  authorization_endpoint: https://drdufsywjuximglgtvet.supabase.co/auth/v1/oauth/authorize
  authorization_server: https://drdufsywjuximglgtvet.supabase.co/auth/v1
  bearer_methods:
  - header
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - S256
  - plain
  registration_endpoint: https://drdufsywjuximglgtvet.supabase.co/auth/v1/oauth/clients/register
  scopes:
  - openid
  - profile
  - email
  - phone
  - offline_access
  token_endpoint: https://drdufsywjuximglgtvet.supabase.co/auth/v1/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: ermy-io-authentication
source_filename: ermy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://ermy.io/.well-known/oauth-protected-resource\n- https://drdufsywjuximglgtvet.supabase.co/.well-known/oauth-authorization-server/auth/v1\n- https://ermy.io/support/\ndocs: https://ermy.io/support/\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://ermy.io/mcp\n  bearer_methods: [header]\n  authorization_server: https://drdufsywjuximglgtvet.supabase.co/auth/v1\n  authorization_endpoint: https://drdufsywjuximglgtvet.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://drdufsywjuximglgtvet.supabase.co/auth/v1/oauth/token\n  registration_endpoint: https://drdufsywjuximglgtvet.supabase.co/auth/v1/oauth/clients/register\n  grant_types: [authorization_code, refresh_token]\n  pkce: [S256, plain]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  scopes: [openid, profile, email, phone, offline_access]\nsummary:\n  style: OAuth 2.0 authorization code with PKCE, advertised\
  \ via RFC 9728 protected-resource metadata; authorization server is a Supabase Auth project.\n  user_sign_in: Users sign in with their email address and a one-time code; there is no password (support page).\n  api_keys: none published\n"
source_yaml_url: https://artifacts.apis.io/ermy-io/authentication/ermy-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Education
- Language Learning
- MCP
- EdTech
- OAuth
---
