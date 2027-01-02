---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BitCLI Authentication
name_suffix: Authentication
oauth_flows: []
overview: BitCLI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: BitCLI
provider_slug: bitcli-io
scheme_count: 3
schemes:
- applies_to: https://mcp.bitcli.io/mcp
  evidence: https://docs.bitcli.io/mcp
  key_prefix: bcli_
  name: BearerApiKey
  scheme: bearer
  type: http
- applies_to: https://mcp.bitcli.io/mcp/sse
  evidence: https://docs.bitcli.io/mcp
  in: query
  name: SseTokenQuery
  param: token
  type: apiKey
- dynamic_client_registration: https://my.bitcli.io/oauth/register
  evidence: https://my.bitcli.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://my.bitcli.io/oauth/authorize
      scopes:
        read:market: ''
        write:alerts: ''
      tokenUrl: https://my.bitcli.io/oauth/token
  name: OAuth2
  pkce: S256
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: bitcli-io-authentication
source_filename: bitcli-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.bitcli.io/mcp\n- https://mcp.bitcli.io/.well-known/oauth-protected-resource\n- https://my.bitcli.io/.well-known/oauth-authorization-server\ndocs: https://docs.bitcli.io/mcp\nsummary: MCP access uses a BitCLI API key (bcli_ prefix) sent as a Bearer token, or OAuth 2.0 with Dynamic Client Registration (authorization server my.bitcli.io); the SSE transport accepts the key as a token query parameter. Keys are generated in Telegram (/list -> Delegate to AI Agent) or on my.bitcli.io, and each key carries a daily_spend_limit_usd cap.\nschemes:\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  key_prefix: bcli_\n  applies_to: https://mcp.bitcli.io/mcp\n  evidence: https://docs.bitcli.io/mcp\n- name: SseTokenQuery\n  type: apiKey\n  in: query\n  param: token\n  applies_to: https://mcp.bitcli.io/mcp/sse\n  evidence: https://docs.bitcli.io/mcp\n- name: OAuth2\n  type: oauth2\n  flows:\n    authorizationCode:\n \
  \     authorizationUrl: https://my.bitcli.io/oauth/authorize\n      tokenUrl: https://my.bitcli.io/oauth/token\n      scopes:\n        read:market: ''\n        write:alerts: ''\n  pkce: S256\n  dynamic_client_registration: https://my.bitcli.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  evidence: https://my.bitcli.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/bitcli-io/authentication/bitcli-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- Trading
- Market Data
- Alerts
- Webhook
- MCP
- AI Agents
---
