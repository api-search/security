---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Altrady Authentication
name_suffix: Authentication
oauth_flows: []
overview: Altrady declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Altrady
provider_slug: altrady-com
scheme_count: 3
schemes:
- api: Altrady Data API
  credentials: API key client_id + client_secret created at https://data.altrady.com/api_keys
  flow: clientCredentials
  guidance: Keep the client_secret on your backend, never in the browser.
  lifetime: Tokens are valid for 30 days on paid plans (trial keys expire 5 days after registration).
  refresh: 'There is no refresh token: call the endpoint again to get a fresh one.'
  source: https://www.altrady.com/market-data/docs/getting-started
  token: JWT bearer access_token
  token_url: https://data.altrady.com/oauth/token
  type: oauth2
- api: Altrady MCP Server
  authorization_url: https://app.altrady.com/oauth/authorize
  client_auth: none (public clients)
  flow: authorizationCode
  pkce: S256
  refresh: refresh_token grant supported
  registration_url: https://app.altrady.com/oauth/register
  revocation_url: https://app.altrady.com/oauth/revoke
  source: https://app.altrady.com/.well-known/oauth-authorization-server
  token_url: https://app.altrady.com/oauth/token
  type: oauth2
- api: Altrady Signal Bot Webhook API
  description: api_key and api_secret — these must match the Altrady API key and secret in the bot settings.
  fields:
  - api_key
  - api_secret
  in: body
  source: https://help.altrady.com/en/tradingview-webhooks/webhook-signal-json-reference
  type: apiKey
slug: altrady-com-authentication
source_filename: altrady-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Altrady authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.altrady.com/market-data/docs/getting-started\ndocs: https://www.altrady.com/market-data/docs/getting-started\nschemes:\n- api: Altrady Data API\n  type: oauth2\n  flow: clientCredentials\n  token_url: https://data.altrady.com/oauth/token\n  credentials: API key client_id + client_secret created at https://data.altrady.com/api_keys\n  token: JWT bearer access_token\n  lifetime: Tokens are valid for 30 days on paid plans (trial keys expire 5 days after registration).\n  refresh: 'There is no refresh token: call the endpoint again to get a fresh one.'\n  guidance: Keep the client_secret on your backend, never in the browser.\n  source: https://www.altrady.com/market-data/docs/getting-started\n- api: Altrady MCP Server\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://app.altrady.com/oauth/authorize\n  token_url: https://app.altrady.com/oauth/token\n  revocation_url:\
  \ https://app.altrady.com/oauth/revoke\n  registration_url: https://app.altrady.com/oauth/register\n  pkce: S256\n  client_auth: none (public clients)\n  refresh: refresh_token grant supported\n  source: https://app.altrady.com/.well-known/oauth-authorization-server\n- api: Altrady Signal Bot Webhook API\n  type: apiKey\n  in: body\n  fields:\n  - api_key\n  - api_secret\n  description: api_key and api_secret — these must match the Altrady API key and secret in the bot settings.\n  source: https://help.altrady.com/en/tradingview-webhooks/webhook-signal-json-reference\nexchange_keys:\n  note: Altrady itself trades on exchanges with exchange API keys the user connects; see https://help.altrady.com/en/api-keys-explained\n  docs: https://help.altrady.com/en/api-keys-explained/how-altrady-protects-your-api-keys\n"
source_yaml_url: https://artifacts.apis.io/altrady-com/authentication/altrady-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- Trading
- Trading Bots
- Market Data
- WebSocket
- MCP
- Cryptocurrency Exchanges
- Webhook
- Fintech
---
