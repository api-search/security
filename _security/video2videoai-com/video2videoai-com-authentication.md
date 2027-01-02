---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Video2Video AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Video2Video AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Video2Video AI
provider_slug: video2videoai-com
scheme_count: 2
schemes:
- flows:
    authorizationCode:
      authorizationUrl: https://video2videoai.com/api/auth/mcp/authorize
      refreshUrl: https://video2videoai.com/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://video2videoai.com/api/auth/mcp/token
  issuer: https://video2videoai.com
  name: oauth2
  pkce: S256
  registration_endpoint: https://video2videoai.com/api/auth/mcp/register
  revocation_endpoint: https://video2videoai.com/api/auth/mcp/revoke
  token_lifetime: a token that lasts an hour and renews itself for up to 30 days of use
  type: oauth2
- description: Create one under Settings → API keys and pass it as a bearer header to the server URL. Keys work on plans that list API access among their features.
  header: Authorization
  in: header
  name: apiKey
  scheme: bearer
  type: http
slug: video2videoai-com-authentication
source_filename: video2videoai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://video2videoai.com/mcp-server\n- https://video2videoai.com/.well-known/oauth-authorization-server\n- https://video2videoai.com/.well-known/oauth-protected-resource\ndocs: https://video2videoai.com/mcp-server\nsummary: 'The MCP server at https://video2videoai.com/mcp accepts an OAuth 2.1 bearer token (authorization code\n  with PKCE S256, dynamic client registration, client ID metadata documents) or an API key sent as Authorization:\n  Bearer. Tokens last an hour and renew for up to 30 days of use (docs).'\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://video2videoai.com/api/auth/mcp/authorize\n      tokenUrl: https://video2videoai.com/api/auth/mcp/token\n      refreshUrl: https://video2videoai.com/api/auth/mcp/token\n      scopes:\n      - openid\n      - profile\n      - email\n      - offline_access\n  pkce: S256\n  registration_endpoint: https://video2videoai.com/api/auth/mcp/register\n\
  \  revocation_endpoint: https://video2videoai.com/api/auth/mcp/revoke\n  issuer: https://video2videoai.com\n  token_lifetime: a token that lasts an hour and renews itself for up to 30 days of use\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: Create one under Settings → API keys and pass it as a bearer header to the server URL. Keys work\n    on plans that list API access among their features.\n"
source_yaml_url: https://artifacts.apis.io/video2videoai-com/authentication/video2videoai-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Video Generation
- Image Generation
- Generative AI
- MCP
- Creative Tools
---
