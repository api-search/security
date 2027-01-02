---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PlayThru Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlayThru declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PlayThru
provider_slug: playthru-io
scheme_count: 2
schemes:
- authorizationUrl: https://playthru.io/oauth/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://playthru.io
  lifetimes:
    access_token: 1-hour
    authorization_code: single-use 5-minute
    refresh_token: valid for 90 days (rotating; only with offline_access)
  limits: up to 25 active OAuth grants
  name: oauth2
  pkce: S256
  registrationUrl: https://playthru.io/oauth/register
  revocationUrl: https://playthru.io/oauth/revoke
  scopes:
  - mcp
  - offline_access
  tokenUrl: https://playthru.io/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  token_prefixes:
    access_token: pt_at_
    refresh_token: pt_rt_
  type: oauth2
  user_verification: 6-digit email OTP code (valid for 10 minutes, up to 5 attempts) plus explicit consent card
- header: Authorization
  issued_at: https://playthru.io/account (AI Connections)
  limits: up to 10 revocable personal API keys
  name: personalApiKey
  note: For CLI and headless clients that prefer static headers.
  prefix: pt_key_
  scheme: bearer
  type: http
slug: playthru-io-authentication
source_filename: playthru-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://playthru.io/learn/assistants/mcp-server-overview\n- https://playthru.io/learn/assistants/custom-http-agents\n- https://playthru.io/.well-known/oauth-protected-resource\n- https://playthru.io/.well-known/oauth-authorization-server\ndocs: https://playthru.io/learn/assistants/mcp-server-overview\nsummary: 'The only public API surface is the remote MCP server at https://playthru.io/mcp. Clients authenticate with OAuth 2.1 + PKCE (S256) and Dynamic Client Registration, or with a revocable personal API key sent as Authorization: Bearer pt_key_...'\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://playthru.io\n  authorizationUrl: https://playthru.io/oauth/authorize\n  tokenUrl: https://playthru.io/oauth/token\n  registrationUrl: https://playthru.io/oauth/register\n  revocationUrl: https://playthru.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n\
  \  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  scopes:\n  - mcp\n  - offline_access\n  token_prefixes:\n    access_token: pt_at_\n    refresh_token: pt_rt_\n  lifetimes:\n    authorization_code: single-use 5-minute\n    access_token: 1-hour\n    refresh_token: valid for 90 days (rotating; only with offline_access)\n  user_verification: 6-digit email OTP code (valid for 10 minutes, up to 5 attempts) plus explicit consent card\n  limits: up to 25 active OAuth grants\n- name: personalApiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  prefix: pt_key_\n  issued_at: https://playthru.io/account (AI Connections)\n  limits: up to 10 revocable personal API keys\n  note: For CLI and headless clients that prefer static headers.\n"
source_yaml_url: https://artifacts.apis.io/playthru-io/authentication/playthru-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sports Betting
- Odds
- Arbitrage
- Alerts
- MCP
- OAuth 2.1
---
