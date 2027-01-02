---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Goodesign Authentication
name_suffix: Authentication
oauth_flows: []
overview: Goodesign declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Goodesign
provider_slug: goodesign-io
scheme_count: 3
schemes:
- description: 'API key sent as "Authorization: Bearer gd_live_..." (docs: "Auth: Authorization: Bearer gd_live_... (or X-API-Key)").'
  key_management: https://www.goodesign.io/account#mcp-api-keys
  key_prefix: gd_live_
  scheme: bearer
  type: http
- description: Alternative header for the same gd_live_ API key.
  in: header
  name: X-API-Key
  type: apiKey
- description: OAuth 2.1 for browser connectors (Claude.ai, ChatGPT) with RFC 9728 protected-resource metadata, RFC 8414 authorization-server metadata, Dynamic Client Registration (RFC 7591), CIMD and mandatory PKCE S256.
  flows:
    authorizationCode:
      authorizationUrl: https://www.goodesign.io/account/oauth/authorize
      refreshUrl: https://www.goodesign.io/api/mcp/oauth/token
      scopes:
        mcp:generate: Run credit-consuming generations
        mcp:read: Read tools, styles, account status and generation jobs
        mcp:upload: Stage input images via upload
      tokenUrl: https://www.goodesign.io/api/mcp/oauth/token
  metadata:
  - status: 200
    url: https://www.goodesign.io/.well-known/oauth-protected-resource
  - status: 200
    url: https://www.goodesign.io/.well-known/oauth-authorization-server
  pkce: S256 (mandatory)
  registration_endpoint: https://www.goodesign.io/api/mcp/oauth/register
  revocation_endpoint: https://www.goodesign.io/api/mcp/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: goodesign-io-authentication
source_filename: goodesign-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.goodesign.io/mcp\ndocs: https://www.goodesign.io/mcp\nname: Goodesign authentication\napplies_to: https://www.goodesign.io/api/mcp\nschemes:\n- type: http\n  scheme: bearer\n  description: 'API key sent as \"Authorization: Bearer gd_live_...\" (docs: \"Auth: Authorization: Bearer gd_live_... (or X-API-Key)\").'\n  key_prefix: gd_live_\n  key_management: https://www.goodesign.io/account#mcp-api-keys\n- type: apiKey\n  in: header\n  name: X-API-Key\n  description: Alternative header for the same gd_live_ API key.\n- type: oauth2\n  description: OAuth 2.1 for browser connectors (Claude.ai, ChatGPT) with RFC 9728 protected-resource metadata, RFC 8414 authorization-server metadata, Dynamic Client Registration (RFC 7591), CIMD and mandatory PKCE S256.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.goodesign.io/account/oauth/authorize\n      tokenUrl: https://www.goodesign.io/api/mcp/oauth/token\n\
  \      refreshUrl: https://www.goodesign.io/api/mcp/oauth/token\n      scopes:\n        mcp:read: Read tools, styles, account status and generation jobs\n        mcp:upload: Stage input images via upload\n        mcp:generate: Run credit-consuming generations\n  registration_endpoint: https://www.goodesign.io/api/mcp/oauth/register\n  revocation_endpoint: https://www.goodesign.io/api/mcp/oauth/revoke\n  pkce: S256 (mandatory)\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  metadata:\n  - url: https://www.goodesign.io/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://www.goodesign.io/.well-known/oauth-authorization-server\n    status: 200\nsecurity_notes:\n- API keys are SHA-256 hashed at rest and can be revoked from the account (showhoo/goodesign-mcp README).\n- Signed render URLs expire after 15 minutes.\nnote: Endpoints above are as published in the authorization-server metadata document; none were called.\n"
source_yaml_url: https://artifacts.apis.io/goodesign-io/authentication/goodesign-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Interior Design
- Virtual Staging
- Real Estate
- Image Generation
- Product Photography
- MCP
---
