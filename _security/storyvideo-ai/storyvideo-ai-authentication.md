---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Story Video Authentication
name_suffix: Authentication
oauth_flows: []
overview: Story Video declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Story Video
provider_slug: storyvideo-ai
scheme_count: 1
schemes:
- applies_to: https://storyvideo.ai/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://storyvideo.ai/api/auth/mcp/authorize
      refreshUrl: https://storyvideo.ai/api/auth/mcp/token
      scopes:
        email: Email address
        offline_access: Refresh tokens
        openid: OpenID Connect sign-in
        profile: Profile
      tokenUrl: https://storyvideo.ai/api/auth/mcp/token
  name: oauth2
  openid_connect: true
  pkce: S256
  registration:
  - client_id_metadata_document
  - dynamic_client_registration
  registration_endpoint: https://storyvideo.ai/api/auth/mcp/register
  revocation_endpoint: https://storyvideo.ai/api/auth/mcp/revoke
  type: oauth2
slug: storyvideo-ai-authentication
source_filename: storyvideo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://storyvideo.ai/mcp-server\n- https://storyvideo.ai/.well-known/oauth-authorization-server\ndocs: https://storyvideo.ai/mcp-server\nsummary: OAuth 2.1 authorization code with PKCE (S256) for the MCP server; public clients register via Client ID Metadata Document or dynamic client registration; tokens are audience-bound to https://storyvideo.ai/mcp and refreshable. No API keys are offered.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://storyvideo.ai/api/auth/mcp/authorize\n      tokenUrl: https://storyvideo.ai/api/auth/mcp/token\n      refreshUrl: https://storyvideo.ai/api/auth/mcp/token\n      scopes:\n        openid: OpenID Connect sign-in\n        profile: Profile\n        email: Email address\n        offline_access: Refresh tokens\n  pkce: S256\n  registration:\n  - client_id_metadata_document\n  - dynamic_client_registration\n  registration_endpoint:\
  \ https://storyvideo.ai/api/auth/mcp/register\n  revocation_endpoint: https://storyvideo.ai/api/auth/mcp/revoke\n  openid_connect: true\n  bearer_methods:\n  - header\n  applies_to: https://storyvideo.ai/mcp\napi_keys:\n  offered: false\n  quote: Every assistant connects by signing in with OAuth, which Claude, ChatGPT, Cursor, VS Code, Codex and Windsurf all support. Scripts with keys are not offered yet.\n"
source_yaml_url: https://artifacts.apis.io/storyvideo-ai/authentication/storyvideo-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Video Generation
- Storytelling
- Children
- Text-to-Speech
- MCP
- Generative AI
---
