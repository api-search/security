---
anonymous_access: false
api_key_in: []
api_specs:
- filename: launchmystore-io-openapi-generated.yml
  format: yaml
  label: LaunchMyStore Admin REST API
  slug: launchmystore-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchmystore-io/openapi/_ae-authored/launchmystore-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: LaunchMyStore Authentication
name_suffix: Authentication
oauth_flows: []
overview: LaunchMyStore declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: LaunchMyStore
provider_slug: launchmystore-io
scheme_count: 5
schemes:
- authorizationUrl_note: GET /apps/oauth/authorize is a merchant-authenticated JSON API used by the LaunchMyStore admin; apps must not redirect merchants to it.
  description: Apps receive an authorization code through the managed install handoff (redirect to the app's /auth endpoint with code, state and an HMAC signature) and exchange it at the token endpoint for an access token and refresh token. Access tokens expire after 24 hours; refresh with grant_type refresh_token.
  docs:
  - https://docs.launchmystore.io/getting-started/install-handoff
  - https://docs.launchmystore.io/api-reference/oauth/token
  flow: authorizationCode
  name: oauth2-app
  revocationUrl: https://api.launchmystore.io/apps/oauth/revoke
  scopes: scopes/launchmystore-io-scopes.yml
  tokenUrl: https://api.launchmystore.io/apps/oauth/token
  type: oauth2
- description: The access token is sent as Authorization Bearer <token> on /api/v1 calls.
  name: bearer
  scheme: bearer
  type: http
- bearerFormat: JWT
  description: App Bridge session tokens (JWTs) for embedded app API calls.
  docs: https://docs.launchmystore.io/app-bridge/session-tokens
  name: session-token
  scheme: bearer
  type: http
- authorizationUrl: https://api.launchmystore.io/mcp/oauth/authorize
  description: OAuth 2.1-style authorization for the remote MCP server (PKCE S256, dynamic client registration, public clients), advertised by RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata.
  docs: https://docs.launchmystore.io/mcp/claude-ai-connector
  flow: authorizationCode
  metadata:
  - https://api.launchmystore.io/.well-known/oauth-protected-resource
  - https://api.launchmystore.io/.well-known/oauth-authorization-server
  name: mcp-oauth
  pkce: S256
  registrationUrl: https://api.launchmystore.io/mcp/oauth/register
  scopes:
  - mcp
  tokenUrl: https://api.launchmystore.io/mcp/oauth/token
  type: oauth2
- description: Long-lived MCP token generated in Settings -> AI Connector (MCP), valid for 1 year; revoked by changing the account password.
  docs: https://docs.launchmystore.io/mcp/overview
  name: mcp-token
  scheme: bearer
  type: http
slug: launchmystore-io-authentication
source_filename: launchmystore-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: LaunchMyStore authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.launchmystore.io/api-reference/authentication\ndocs: https://docs.launchmystore.io/api-reference/authentication\nschemes:\n  - name: oauth2-app\n    type: oauth2\n    flow: authorizationCode\n    description: Apps receive an authorization code through the managed install handoff (redirect to the app's /auth endpoint with code, state and an HMAC signature) and exchange it at the token endpoint for an access token and refresh token. Access tokens expire after 24 hours; refresh with grant_type refresh_token.\n    tokenUrl: https://api.launchmystore.io/apps/oauth/token\n    revocationUrl: https://api.launchmystore.io/apps/oauth/revoke\n    authorizationUrl_note: GET /apps/oauth/authorize is a merchant-authenticated JSON API used by the LaunchMyStore admin; apps must not redirect merchants to it.\n    scopes: scopes/launchmystore-io-scopes.yml\n    docs:\n      - https://docs.launchmystore.io/getting-started/install-handoff\n\
  \      - https://docs.launchmystore.io/api-reference/oauth/token\n  - name: bearer\n    type: http\n    scheme: bearer\n    description: The access token is sent as Authorization Bearer <token> on /api/v1 calls.\n  - name: session-token\n    type: http\n    scheme: bearer\n    bearerFormat: JWT\n    description: App Bridge session tokens (JWTs) for embedded app API calls.\n    docs: https://docs.launchmystore.io/app-bridge/session-tokens\n  - name: mcp-oauth\n    type: oauth2\n    flow: authorizationCode\n    description: OAuth 2.1-style authorization for the remote MCP server (PKCE S256, dynamic client registration, public clients), advertised by RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata.\n    authorizationUrl: https://api.launchmystore.io/mcp/oauth/authorize\n    tokenUrl: https://api.launchmystore.io/mcp/oauth/token\n    registrationUrl: https://api.launchmystore.io/mcp/oauth/register\n    pkce: S256\n    scopes:\n      - mcp\n    metadata:\n  \
  \    - https://api.launchmystore.io/.well-known/oauth-protected-resource\n      - https://api.launchmystore.io/.well-known/oauth-authorization-server\n    docs: https://docs.launchmystore.io/mcp/claude-ai-connector\n  - name: mcp-token\n    type: http\n    scheme: bearer\n    description: Long-lived MCP token generated in Settings -> AI Connector (MCP), valid for 1 year; revoked by changing the account password.\n    docs: https://docs.launchmystore.io/mcp/overview\nwebhook_signing:\n  header: X-LMS-Hmac-SHA256\n  algorithm: HMAC-SHA256 over the raw body, base64\n  docs: https://docs.launchmystore.io/api-reference/webhooks/verification\n"
source_yaml_url: https://artifacts.apis.io/launchmystore-io/authentication/launchmystore-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- E-Commerce
- Online Store
- Commerce Platform
- Webhook
- MCP
- App Platform
- Storefront
---
