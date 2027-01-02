---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Fexr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fexr declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Fexr
provider_slug: fexr-io
scheme_count: 5
schemes:
- description: Basic endpoints use your API key as a standard bearer token. API keys come with Fexr Plus or Fexr Desk and are created in the dashboard (app.fexr.io/settings?tab=api).
  name: API key (bearer)
  scheme: bearer
  source: https://fexr.io/api
  type: http
- description: A valid X-API-Key header (or ?api_key= query param) is required to view API documentation (401 body of https://api.fexr.io/openapi.json).
  header: X-API-Key
  in: header
  name: API key header for docs
  source: https://api.fexr.io/openapi.json
  type: apiKey
- description: Wallet & Execution calls require DPoP — a fresh signed proof on every request; calls that move funds or place orders also need a DPoP proof. JS, Python and Go helpers handle key generation and proof minting.
  name: DPoP
  source: https://fexr.io/webhooks
  standard: RFC 9449
  type: dpop
- dynamic_client_registration: https://api.fexr.io/mcp/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.fexr.io/mcp/oauth/authorize
      pkce: S256
      scopes:
      - mcp:connect
      - mcp:trade
      - offline_access
      tokenUrl: https://api.fexr.io/mcp/oauth/token
  name: OAuth 2.0 (MCP)
  source: https://api.fexr.io/.well-known/oauth-authorization-server
  type: oauth2
- description: Unpaid calls return HTTP 402 with an x402 challenge; retry with an X-PAYMENT header, paid in USDC on Base mainnet, no account or key needed.
  name: x402 pay-per-call
  source: https://fexr.io/mcp
  type: x402
slug: fexr-io-authentication
source_filename: fexr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://fexr.io/api\n- https://fexr.io/mcp\n- https://fexr.io/webhooks\n- https://api.fexr.io/.well-known/oauth-authorization-server\n- https://api.fexr.io/openapi.json\ndocs: https://fexr.io/api\nschemes:\n- name: API key (bearer)\n  type: http\n  scheme: bearer\n  description: Basic endpoints use your API key as a standard bearer token. API keys come with Fexr Plus or Fexr Desk and are created in the dashboard (app.fexr.io/settings?tab=api).\n  source: https://fexr.io/api\n- name: API key header for docs\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: A valid X-API-Key header (or ?api_key= query param) is required to view API documentation (401 body of https://api.fexr.io/openapi.json).\n  source: https://api.fexr.io/openapi.json\n- name: DPoP\n  type: dpop\n  standard: RFC 9449\n  description: Wallet & Execution calls require DPoP — a fresh signed proof on every request; calls that move funds or place\
  \ orders also need a DPoP proof. JS, Python and Go helpers handle key generation and proof minting.\n  source: https://fexr.io/webhooks\n- name: OAuth 2.0 (MCP)\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.fexr.io/mcp/oauth/authorize\n      tokenUrl: https://api.fexr.io/mcp/oauth/token\n      pkce: S256\n      scopes:\n      - mcp:connect\n      - mcp:trade\n      - offline_access\n  dynamic_client_registration: https://api.fexr.io/mcp/oauth/register\n  source: https://api.fexr.io/.well-known/oauth-authorization-server\n- name: x402 pay-per-call\n  type: x402\n  description: Unpaid calls return HTTP 402 with an x402 challenge; retry with an X-PAYMENT header, paid in USDC on Base mainnet, no account or key needed.\n  source: https://fexr.io/mcp\nsummary: API key bearer for basic REST endpoints, DPoP (RFC 9449) for wallet/execution, OAuth 2.0 authorization code + PKCE for the MCP servers, and x402 micropayments for keyless pay-per-call.\n"
source_yaml_url: https://artifacts.apis.io/fexr-io/authentication/fexr-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Cryptocurrency
- Trading
- Wallets
- AI Agents
- MCP
- Market Data
- x402
- Webhook
- DeFi
---
