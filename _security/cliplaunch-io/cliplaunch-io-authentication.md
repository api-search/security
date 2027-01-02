---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ClipLaunch Authentication
name_suffix: Authentication
oauth_flows: []
overview: ClipLaunch declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ClipLaunch
provider_slug: cliplaunch-io
scheme_count: 2
schemes:
- authorization_endpoint: https://cliplaunch.io/api/auth/oauth2/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dpop_signing_alg_values_supported:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  evidence: https://cliplaunch.io/.well-known/oauth-authorization-server/api/auth
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://cliplaunch.io/api/auth
  name: oauth2
  pkce:
  - S256
  protected_resource_metadata: https://cliplaunch.io/.well-known/oauth-protected-resource/api/mcp
  registration_endpoint: https://cliplaunch.io/api/auth/oauth2/register
  token_endpoint: https://cliplaunch.io/api/auth/oauth2/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
- evidence: https://cliplaunch.io/docs/mcp
  header: Authorization
  issued_at: Studio Settings, Agent access
  key_prefix: clk_
  name: agent-key
  note: 'Docs: ''Cursor and Claude Desktop through mcp-remote can use an agent key, made under Settings, Agent access.'' Keys are stored hashed (''scrambled form'') per the privacy policy.'
  scheme: bearer
  type: http
slug: cliplaunch-io-authentication
source_filename: cliplaunch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://cliplaunch.io/docs/mcp\n- https://cliplaunch.io/.well-known/oauth-protected-resource\n- https://cliplaunch.io/.well-known/oauth-authorization-server/api/auth\ndocs: https://cliplaunch.io/docs/mcp\nsummary: 'The MCP server at https://cliplaunch.io/api/mcp accepts an OAuth 2.0 bearer token (claude.ai, ChatGPT,\n  Claude Code and mcp-remote sign in through the browser) or an agent key sent as ''Authorization: Bearer clk_...''\n  made under Settings, Agent access. Anonymous calls answer 401 with WWW-Authenticate pointing at the RFC 9728 protected-resource\n  metadata.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  issuer: https://cliplaunch.io/api/auth\n  authorization_endpoint: https://cliplaunch.io/api/auth/oauth2/authorize\n  token_endpoint: https://cliplaunch.io/api/auth/oauth2/token\n  registration_endpoint: https://cliplaunch.io/api/auth/oauth2/register\n  pkce:\n  - S256\n  grant_types:\n\
  \  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  client_id_metadata_document_supported: true\n  protected_resource_metadata: https://cliplaunch.io/.well-known/oauth-protected-resource/api/mcp\n  bearer_methods:\n  - header\n  dpop_signing_alg_values_supported:\n  - EdDSA\n  - ES256\n  - ES512\n  - PS256\n  - RS256\n  evidence: https://cliplaunch.io/.well-known/oauth-authorization-server/api/auth\n- name: agent-key\n  type: http\n  scheme: bearer\n  key_prefix: clk_\n  header: Authorization\n  issued_at: Studio Settings, Agent access\n  note: 'Docs: ''Cursor and Claude Desktop through mcp-remote can use an agent key, made under Settings, Agent access.''\n    Keys are stored hashed (''scrambled form'') per the privacy policy.'\n  evidence: https://cliplaunch.io/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/cliplaunch-io/authentication/cliplaunch-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video
- Marketing
- Advertising
- Generative AI
- MCP
- Social Media
- Video Editing
---
