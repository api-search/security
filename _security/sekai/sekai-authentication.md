---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Sekai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sekai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sekai
provider_slug: sekai
scheme_count: 1
schemes:
- authorization_endpoint: https://mcp.sekai.ai/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://mcp.sekai.ai/
  name: sekai-oauth
  pkce:
  - S256
  registration_endpoint: https://mcp.sekai.ai/register
  revocation_endpoint: https://mcp.sekai.ai/revoke
  scopes:
  - mcp
  - assets:read
  - upload:write
  - publish:write
  - jobs:read
  token_endpoint: https://mcp.sekai.ai/token
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: sekai-authentication
source_filename: sekai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://mcp.sekai.ai/.well-known/oauth-authorization-server\n- https://mcp.sekai.ai/.well-known/oauth-protected-resource/mcp\n- https://sekai.ai/mcp.md\ndocs: https://mcp.sekai.ai/connect\nsummary: OAuth 2.0 authorization code with PKCE (S256) and dynamic client registration against the person's own Sekai account; bearer token in the Authorization header. No API keys.\nschemes:\n- name: sekai-oauth\n  type: oauth2\n  flow: authorizationCode\n  issuer: https://mcp.sekai.ai/\n  authorization_endpoint: https://mcp.sekai.ai/authorize\n  token_endpoint: https://mcp.sekai.ai/token\n  registration_endpoint: https://mcp.sekai.ai/register\n  revocation_endpoint: https://mcp.sekai.ai/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n  scopes:\n  - mcp\n  - assets:read\n  - upload:write\n\
  \  - publish:write\n  - jobs:read\n"
source_yaml_url: https://artifacts.apis.io/sekai/authentication/sekai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Games
- Generative AI
- MCP
- Consumer
- Creator Platform
- Mobile App
---
