---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AIImagine Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIImagine declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AIImagine
provider_slug: aiimagine-ai
scheme_count: 2
schemes:
- client_id_metadata_document_supported: true
  discovery: WWW-Authenticate on 401 names resource_metadata https://aiimagine.ai/.well-known/oauth-protected-resource
  flows:
    authorizationCode:
      authorizationUrl: https://aiimagine.ai/api/auth/mcp/authorize
      pkce: S256
      refreshUrl: https://aiimagine.ai/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://aiimagine.ai/api/auth/mcp/token
  name: oauth2
  registration_endpoint: https://aiimagine.ai/api/auth/mcp/register
  resource: https://aiimagine.ai/mcp
  revocation_endpoint: https://aiimagine.ai/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- description: Personal API key created under Settings → API keys, sent as a bearer header in place of OAuth. Included with any paid plan or credit pack.
  in: header
  name: apiKey
  scheme: bearer
  type: http
slug: aiimagine-ai-authentication
source_filename: aiimagine-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aiimagine.ai/mcp-server\n- https://aiimagine.ai/.well-known/oauth-authorization-server\n- https://aiimagine.ai/.well-known/oauth-protected-resource\ndocs: https://aiimagine.ai/mcp-server\nsummary: The only programmatic surface is the remote MCP server at https://aiimagine.ai/mcp. Interactive assistants authorize with OAuth 2.1 (authorization code + PKCE S256, dynamic client registration or a client metadata document, consent screen); the token is bound to the MCP resource. Scripts and browserless agents use a personal API key from Settings → API keys sent as a bearer header, available on paid plans and credit packs (a 403 with a key means no paid plan or pack).\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://aiimagine.ai/api/auth/mcp/authorize\n      tokenUrl: https://aiimagine.ai/api/auth/mcp/token\n      refreshUrl: https://aiimagine.ai/api/auth/mcp/token\n\
  \      pkce: S256\n      scopes: [openid, profile, email, offline_access]\n  registration_endpoint: https://aiimagine.ai/api/auth/mcp/register\n  revocation_endpoint: https://aiimagine.ai/api/auth/mcp/revoke\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  resource: https://aiimagine.ai/mcp\n  discovery: WWW-Authenticate on 401 names resource_metadata https://aiimagine.ai/.well-known/oauth-protected-resource\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  description: Personal API key created under Settings → API keys, sent as a bearer header in place of OAuth. Included with any paid plan or credit pack.\n"
source_yaml_url: https://artifacts.apis.io/aiimagine-ai/authentication/aiimagine-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fantasy Maps
- Image Generation
- Generative AI
- Tabletop Gaming
- Worldbuilding
- MCP
---
