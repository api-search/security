---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AIBanana2.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIBanana2.com secures its APIs with oauth2 and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AIBanana2.com
provider_slug: aibanana2-com
scheme_count: 2
schemes:
- authorization_server_metadata: https://aibanana2.com/.well-known/oauth-authorization-server
  code_challenge_methods:
  - S256
  description: OAuth 2.1 with authorization-code + PKCE, used by MCP clients (Claude, ChatGPT, Codex, Cursor, VS Code, Windsurf). Clients may register by RFC 7591 Dynamic Client Registration or by a Client ID Metadata Document. The issued token is valid only for https://aibanana2.com/mcp.
  docs: https://aibanana2.com/mcp-server
  flows:
    authorizationCode:
      authorizationUrl: https://aibanana2.com/api/auth/mcp/authorize
      refreshUrl: https://aibanana2.com/api/auth/mcp/token
      scopes:
        email: The user's email address.
        offline_access: Issue a refresh token so the client can renew without reprompting.
        openid: Issue an ID token identifying the signed-in AIBanana2.com user.
        profile: Basic profile information from the authenticated user.
      tokenUrl: https://aibanana2.com/api/auth/mcp/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://aibanana2.com
  jwks_uri: https://aibanana2.com/api/auth/mcp/jwks
  name: oauth2
  pkce: required
  protected_resource_metadata: https://aibanana2.com/.well-known/oauth-protected-resource
  registration_endpoint: https://aibanana2.com/api/auth/mcp/register
  response_types:
  - code
  revocation_endpoint: https://aibanana2.com/api/auth/mcp/revoke
  sources:
  - https://aibanana2.com/.well-known/oauth-authorization-server
  - https://aibanana2.com/.well-known/oauth-protected-resource
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
  userinfo_endpoint: https://aibanana2.com/api/auth/mcp/userinfo
- bearerFormat: api-key
  description: 'API key from Settings → API keys, sent as "Authorization: Bearer <key>" to https://aibanana2.com/mcp. Available on the Agent and Brokerage plans; requests with an API key whose plan has no API access return 403.'
  docs: https://aibanana2.com/mcp-server
  management_url: https://aibanana2.com/settings/apikeys
  name: bearerAuth
  plan_restriction: Agent and Brokerage plans only
  scheme: bearer
  sources:
  - https://aibanana2.com/mcp-server
  - https://aibanana2.com/mcp/server-card
  type: http
slug: aibanana2-com-authentication
source_filename: aibanana2-com-authentication.yml
source_heading: Authentication Profile
source_url: https://aibanana2.com/mcp-server
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aibanana2.com/mcp-server\nsources:\n- https://aibanana2.com/mcp-server\n- https://aibanana2.com/mcp-server.md\n- https://aibanana2.com/.well-known/oauth-protected-resource\n- https://aibanana2.com/.well-known/oauth-authorization-server\n- https://aibanana2.com/mcp/server-card\ndocs: https://aibanana2.com/mcp-server\nsummary:\n  types:\n  - oauth2\n  - http\n  surface: Single MCP server at https://aibanana2.com/mcp. The first JSON-RPC\n    call from an unauthenticated client returns 401 and points at the\n    OAuth 2.0 protected-resource metadata; API-key bearer tokens are also\n    accepted on Agent and Brokerage plans.\nschemes:\n- name: oauth2\n  type: oauth2\n  description: >-\n    OAuth 2.1 with authorization-code + PKCE, used by MCP clients (Claude,\n    ChatGPT, Codex, Cursor, VS Code, Windsurf). Clients may register by\n    RFC 7591 Dynamic Client Registration or by a Client ID Metadata Document.\n    The issued\
  \ token is valid only for https://aibanana2.com/mcp.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://aibanana2.com/api/auth/mcp/authorize\n      tokenUrl: https://aibanana2.com/api/auth/mcp/token\n      refreshUrl: https://aibanana2.com/api/auth/mcp/token\n      scopes:\n        openid: Issue an ID token identifying the signed-in AIBanana2.com user.\n        profile: Basic profile information from the authenticated user.\n        email: The user's email address.\n        offline_access: Issue a refresh token so the client can renew without\n          reprompting.\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce: required\n  code_challenge_methods: [S256]\n  response_types: [code]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  registration_endpoint: https://aibanana2.com/api/auth/mcp/register\n  revocation_endpoint: https://aibanana2.com/api/auth/mcp/revoke\n  userinfo_endpoint: https://aibanana2.com/api/auth/mcp/userinfo\n\
  \  jwks_uri: https://aibanana2.com/api/auth/mcp/jwks\n  issuer: https://aibanana2.com\n  protected_resource_metadata: https://aibanana2.com/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://aibanana2.com/.well-known/oauth-authorization-server\n  docs: https://aibanana2.com/mcp-server\n  sources:\n  - https://aibanana2.com/.well-known/oauth-authorization-server\n  - https://aibanana2.com/.well-known/oauth-protected-resource\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: >-\n    API key from Settings → API keys, sent as \"Authorization: Bearer <key>\"\n    to https://aibanana2.com/mcp. Available on the Agent and Brokerage plans;\n    requests with an API key whose plan has no API access return 403.\n  bearerFormat: api-key\n  management_url: https://aibanana2.com/settings/apikeys\n  plan_restriction: Agent and Brokerage plans only\n  docs: https://aibanana2.com/mcp-server\n  sources:\n  - https://aibanana2.com/mcp-server\n  - https://aibanana2.com/mcp/server-card\n"
source_yaml_url: https://artifacts.apis.io/aibanana2-com/authentication/aibanana2-com-authentication.yml
summary_line: oauth2/http · 2 schemes
tags:
- Virtual Staging
- Real Estate
- Interior Design
- Listing Photos
- AI Image Generation
- Photo Editing
- MCP
---
