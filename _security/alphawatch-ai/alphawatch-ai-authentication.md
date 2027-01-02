---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Alphawatch AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alphawatch AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Alphawatch AI
provider_slug: alphawatch-ai
scheme_count: 1
schemes:
- bearer_methods_supported:
  - header
  dynamic_client_registration: https://console.alphawatch.ai/api/oauth2/register
  evidence:
  - https://console.alphawatch.ai/.well-known/oauth-protected-resource
  - https://console.alphawatch.ai/.well-known/oauth-authorization-server
  flows:
    authorization_code:
      authorization_url: https://console.alphawatch.ai/auth/oauth2/authorize
      pkce: S256
      token_url: https://console.alphawatch.ai/api/oauth2/token
    device_code:
      device_authorization_url: https://console.alphawatch.ai/api/oauth2/device_authorization
      token_url: https://console.alphawatch.ai/api/oauth2/token
    refresh_token: true
  introspection_endpoint: https://console.alphawatch.ai/api/oauth2/introspect
  issuer: https://console.alphawatch.ai
  name: oauth2
  resource: https://console.alphawatch.ai/mcp
  revocation_endpoint: https://console.alphawatch.ai/api/oauth2/revoke
  scopes:
  - mcp:read
  - mcp:write
  - mcp:admin
  - openid
  - email
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
  userinfo_endpoint: https://console.alphawatch.ai/api/oauth2/userinfo
slug: alphawatch-ai-authentication
source_filename: alphawatch-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://console.alphawatch.ai/.well-known/oauth-authorization-server\ndocs: null\nsummary: >-\n  Alphawatch AI publishes no API documentation. The only authentication facts available are the OAuth 2.0\n  discovery documents served (HTTP 200, application/json, fetched with GET 2026-12-09) at\n  https://console.alphawatch.ai/.well-known/oauth-protected-resource (RFC 9728) and\n  https://console.alphawatch.ai/.well-known/oauth-authorization-server (RFC 8414). They describe an OAuth 2.0\n  authorization server protecting an MCP resource at https://console.alphawatch.ai/mcp. The console host was found\n  by host discovery, not linked from alphawatch.ai; no token, registration, userinfo or MCP endpoint was called.\nschemes:\n- name: oauth2\n  type: oauth2\n  resource: https://console.alphawatch.ai/mcp\n  bearer_methods_supported: [header]\n  issuer: https://console.alphawatch.ai\n  flows:\n    authorization_code:\n      authorization_url:\
  \ https://console.alphawatch.ai/auth/oauth2/authorize\n      token_url: https://console.alphawatch.ai/api/oauth2/token\n      pkce: S256\n    device_code:\n      device_authorization_url: https://console.alphawatch.ai/api/oauth2/device_authorization\n      token_url: https://console.alphawatch.ai/api/oauth2/token\n    refresh_token: true\n  dynamic_client_registration: https://console.alphawatch.ai/api/oauth2/register\n  revocation_endpoint: https://console.alphawatch.ai/api/oauth2/revoke\n  introspection_endpoint: https://console.alphawatch.ai/api/oauth2/introspect\n  userinfo_endpoint: https://console.alphawatch.ai/api/oauth2/userinfo\n  token_endpoint_auth_methods_supported: [none]\n  scopes: [mcp:read, mcp:write, mcp:admin, openid, email]\n  evidence:\n  - https://console.alphawatch.ai/.well-known/oauth-protected-resource\n  - https://console.alphawatch.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/alphawatch-ai/authentication/alphawatch-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Data Enrichment
- Web Data
- Financial Research
- Generative AI
- Y Combinator
---
