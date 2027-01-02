---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TranslateManga.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: TranslateManga.ai declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TranslateManga.ai
provider_slug: translatemanga-ai
scheme_count: 2
schemes:
- authorization_url: https://translatemanga.ai/api/auth/mcp/authorize
  evidence: probed /.well-known/oauth-authorization-server 200 and /.well-known/oauth-protected-resource 200 on 2026-12-24
  flows:
  - authorization_code
  - refresh_token
  metadata: https://translatemanga.ai/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://translatemanga.ai/.well-known/oauth-protected-resource
  registration_url: https://translatemanga.ai/api/auth/mcp/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_url: https://translatemanga.ai/api/auth/mcp/token
  type: oauth2
- description: API key from Settings -> API keys sent as a bearer header; Omnibus plan and team plans only.
  evidence: https://translatemanga.ai/mcp-server.md
  name: apiKey
  scheme: bearer
  type: http
slug: translatemanga-ai-authentication
source_filename: translatemanga-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://translatemanga.ai/mcp-server.md\ndocs: https://translatemanga.ai/mcp-server\nsummary: The MCP server at https://translatemanga.ai/mcp uses OAuth 2.1 (authorization code + PKCE S256, consent screen, dynamic client registration or Client ID Metadata Document); tokens are audience-bound to https://translatemanga.ai/mcp. API keys from Settings -> API keys may be sent as a bearer header instead, on the Omnibus plan and team plans (403 when the key's plan has no API access).\nschemes:\n- name: oauth2\n  type: oauth2\n  flows: [authorization_code, refresh_token]\n  pkce: S256\n  authorization_url: https://translatemanga.ai/api/auth/mcp/authorize\n  token_url: https://translatemanga.ai/api/auth/mcp/token\n  registration_url: https://translatemanga.ai/api/auth/mcp/register\n  metadata: https://translatemanga.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://translatemanga.ai/.well-known/oauth-protected-resource\n\
  \  scopes: [openid, profile, email, offline_access]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  evidence: probed /.well-known/oauth-authorization-server 200 and /.well-known/oauth-protected-resource 200 on 2026-12-24\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: API key from Settings -> API keys sent as a bearer header; Omnibus plan and team plans only.\n  evidence: https://translatemanga.ai/mcp-server.md\n"
source_yaml_url: https://artifacts.apis.io/translatemanga-ai/authentication/translatemanga-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Manga
- Translation
- Comics
- OCR
- Artificial Intelligence
- MCP
- Localization
---
