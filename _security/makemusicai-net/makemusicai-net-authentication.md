---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MakeMusicAI.net Authentication
name_suffix: Authentication
oauth_flows: []
overview: MakeMusicAI.net declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MakeMusicAI.net
provider_slug: makemusicai-net
scheme_count: 1
schemes:
- bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://makemusicai.net/api/auth/mcp/authorize
      refreshUrl: https://makemusicai.net/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://makemusicai.net/api/auth/mcp/token
  name: makemusicaiOAuth
  pkce: S256
  quote: OAuth is the only way in for now, with no API keys.
  registration_endpoint: https://makemusicai.net/api/auth/mcp/register
  resource: https://makemusicai.net/mcp
  revocation_endpoint: https://makemusicai.net/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: makemusicai-net-authentication
source_filename: makemusicai-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://makemusicai.net/mcp-server.md\n- https://makemusicai.net/.well-known/oauth-authorization-server\n- https://makemusicai.net/.well-known/oauth-protected-resource\ndocs: https://makemusicai.net/mcp-server\nsummary: The only programmatic surface (the remote MCP server) is protected by OAuth 2.1 authorization code with PKCE; clients register dynamically or via a client ID metadata document and receive a token scoped to https://makemusicai.net/mcp. The docs state there are no API keys.\nschemes:\n- name: makemusicaiOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://makemusicai.net/api/auth/mcp/authorize\n      tokenUrl: https://makemusicai.net/api/auth/mcp/token\n      refreshUrl: https://makemusicai.net/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  registration_endpoint: https://makemusicai.net/api/auth/mcp/register\n  client_id_metadata_document_supported:\
  \ true\n  revocation_endpoint: https://makemusicai.net/api/auth/mcp/revoke\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  bearer_methods: [header]\n  resource: https://makemusicai.net/mcp\n  quote: OAuth is the only way in for now, with no API keys.\n"
source_yaml_url: https://artifacts.apis.io/makemusicai-net/authentication/makemusicai-net-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Music
- Audio Generation
- Game Development
- MCP
---
