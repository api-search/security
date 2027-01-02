---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 2chat-io-api-openapi-generated.yml
  format: yaml
  label: 2Chat API
  slug: 2chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2chat-io/openapi/_ae-authored/2chat-io-api-openapi-generated.yml
- filename: 2chat-io-voice-sdk-openapi-generated.yml
  format: yaml
  label: 2Chat Voice SDK API
  slug: voice-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2chat-io/openapi/_ae-authored/2chat-io-voice-sdk-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: 2Chat Authentication
name_suffix: Authentication
oauth_flows: []
overview: 2Chat declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: 2Chat
provider_slug: 2chat-io
scheme_count: 3
schemes:
- applies_to: 2Chat REST API (https://api.p.2chat.io/open)
  description: We enforce HTTP-header-based API-key authentication on the endpoints that provide functionality. Your API Key can be obtained after signing up for the service, and renewed/changed at any time.
  header: X-User-API-Key
  in: header
  key_management: https://app.2chat.io/developers?tab=api-access
  name: X-User-API-Key
  notes: Same-origin policy is enforced; calling the API from a browser results in CORS errors and leaks the key.
  test_endpoint: GET /open/info
  type: apiKey
- applies_to: '@2chat/voice-sdk in the browser'
  bearerFormat: JWT
  description: Short-lived SDK JWTs are minted server-side with POST /open/sdk/access-token so the long-lived API key stays off the browser.
  name: Voice SDK JWT
  scheme: bearer
  type: http
- applies_to: 2Chat MCP Server (https://mcp.2chat.io/mcp)
  description: The 2Chat MCP server uses OAuth 2.1 exclusively. There is no API-key option.
  dynamic_client_registration: https://mcp.2chat.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.2chat.io/authorize
      refreshUrl: https://mcp.2chat.io/token
      scopes:
        offline_access: Refresh tokens
        openid: OpenID Connect sign-in
      tokenUrl: https://mcp.2chat.io/token
  metadata:
    authorization_server: https://mcp.2chat.io/.well-known/oauth-authorization-server
    protected_resource: https://mcp.2chat.io/.well-known/oauth-protected-resource
  name: MCP OAuth 2.1
  pkce: S256
  type: oauth2
slug: 2chat-io-authentication
source_filename: 2chat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 2Chat authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://developers.2chat.co/docs/API/authentication\ndocs: https://developers.2chat.co/docs/API/authentication\nschemes:\n- name: X-User-API-Key\n  type: apiKey\n  in: header\n  header: X-User-API-Key\n  applies_to: 2Chat REST API (https://api.p.2chat.io/open)\n  description: We enforce HTTP-header-based API-key authentication on the endpoints that provide functionality. Your API Key can be obtained after signing up for the service, and renewed/changed at any\n    time.\n  key_management: https://app.2chat.io/developers?tab=api-access\n  test_endpoint: GET /open/info\n  notes: Same-origin policy is enforced; calling the API from a browser results in CORS errors and leaks the key.\n- name: Voice SDK JWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: '@2chat/voice-sdk in the browser'\n  description: Short-lived SDK JWTs are minted server-side with POST /open/sdk/access-token so\
  \ the long-lived API key stays off the browser.\n- name: MCP OAuth 2.1\n  type: oauth2\n  applies_to: 2Chat MCP Server (https://mcp.2chat.io/mcp)\n  description: The 2Chat MCP server uses OAuth 2.1 exclusively. There is no API-key option.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.2chat.io/authorize\n      tokenUrl: https://mcp.2chat.io/token\n      refreshUrl: https://mcp.2chat.io/token\n      scopes:\n        openid: OpenID Connect sign-in\n        offline_access: Refresh tokens\n  pkce: S256\n  dynamic_client_registration: https://mcp.2chat.io/register\n  metadata:\n    authorization_server: https://mcp.2chat.io/.well-known/oauth-authorization-server\n    protected_resource: https://mcp.2chat.io/.well-known/oauth-protected-resource\ndocs_all:\n- https://developers.2chat.co/docs/API/authentication\n- https://developers.2chat.co/docs/Voice-SDK/authentication\n- https://developers.2chat.co/docs/MCP/setup\n"
source_yaml_url: https://artifacts.apis.io/2chat-io/authentication/2chat-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- WhatsApp
- Messaging
- SMS
- Voice
- Phone Numbers
- Webhook
- MCP
- Customer Service
- Conversations
---
