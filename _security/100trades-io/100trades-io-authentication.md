---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: 100Trades Authentication
name_suffix: Authentication
oauth_flows: []
overview: 100Trades declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: 100Trades
provider_slug: 100trades-io
scheme_count: 1
schemes:
- applies_to: https://100trades.io/mcp
  authorization_url: https://idzcseddiavbziqdyasc.supabase.co/auth/v1/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  name: oauth2
  registration_endpoint: https://idzcseddiavbziqdyasc.supabase.co/auth/v1/oauth/clients/register
  scopes_supported_by_authorization_server:
  - openid
  - profile
  - email
  - phone
  - offline_access
  scopes_supported_by_resource: []
  token_url: https://idzcseddiavbziqdyasc.supabase.co/auth/v1/oauth/token
  type: oauth2
slug: 100trades-io-authentication
source_filename: 100trades-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://100trades.io/.well-known/oauth-protected-resource\n- https://idzcseddiavbziqdyasc.supabase.co/auth/v1/.well-known/oauth-authorization-server\n- https://100trades.io/articles/review-your-trades-with-ai/\ndocs: https://100trades.io/articles/review-your-trades-with-ai/\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://100trades.io/mcp\n  flow: authorizationCode\n  authorization_url: https://idzcseddiavbziqdyasc.supabase.co/auth/v1/oauth/authorize\n  token_url: https://idzcseddiavbziqdyasc.supabase.co/auth/v1/oauth/token\n  registration_endpoint: https://idzcseddiavbziqdyasc.supabase.co/auth/v1/oauth/clients/register\n  bearer_methods: [header]\n  scopes_supported_by_resource: []\n  scopes_supported_by_authorization_server: [openid, profile, email, phone, offline_access]\nsummary: The MCP connector is an OAuth 2.0 protected resource (RFC 9728 metadata served, 401 with WWW-Authenticate resource_metadata);\
  \ the authorization server is the provider's Supabase Auth project with dynamic client registration. Users sign in with an email code or Google and choose Allow.\n"
source_yaml_url: https://artifacts.apis.io/100trades-io/authentication/100trades-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Trading
- Prop Trading
- Fintech
- Analytics
- MCP
- Risk Management
- Simulation
---
