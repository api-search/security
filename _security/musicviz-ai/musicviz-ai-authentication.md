---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MusicViz.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: MusicViz.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MusicViz.ai
provider_slug: musicviz-ai
scheme_count: 1
schemes:
- applies_to:
  - https://musicviz.ai/mcp
  authorization_url: https://musicviz.ai/api/auth/mcp/authorize
  bearer_methods:
  - header
  evidence: https://musicviz.ai/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: true
  registration: Client ID Metadata Document or dynamic client registration (registration_endpoint advertised in authorization-server metadata)
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_url: https://musicviz.ai/api/auth/mcp/token
  type: oauth2
slug: musicviz-ai-authentication
source_filename: musicviz-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://musicviz.ai/mcp-server\n- https://musicviz.ai/.well-known/oauth-authorization-server\n- https://musicviz.ai/.well-known/oauth-protected-resource\n- https://musicviz.ai/mcp/server-card\ndocs: https://musicviz.ai/mcp-server\nsummary: The only programmatic surface (the MCP server at https://musicviz.ai/mcp) uses OAuth 2.1 authorization code with PKCE and refresh tokens; tokens are scoped to the MCP resource. API keys are not\n  offered.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: true\n  authorization_url: https://musicviz.ai/api/auth/mcp/authorize\n  token_url: https://musicviz.ai/api/auth/mcp/token\n  registration: Client ID Metadata Document or dynamic client registration (registration_endpoint advertised in authorization-server metadata)\n  bearer_methods:\n  - header\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  applies_to:\n  -\
  \ https://musicviz.ai/mcp\n  evidence: https://musicviz.ai/.well-known/oauth-authorization-server\napi_keys:\n  offered: false\n  quote: 'API keys aren''t offered: each client connects through an OAuth sign-in, which Claude, ChatGPT, Cursor, VS Code, Codex and Windsurf all support.'\n  discrepancy: The provider-served MCP server card (https://musicviz.ai/mcp/server-card) describes the Authorization header as \"OAuth 2.1 bearer token ... or an API key from /settings/apikeys\", which contradicts\n    the docs page; recorded as published, not verified (account pages were not called).\n"
source_yaml_url: https://artifacts.apis.io/musicviz-ai/authentication/musicviz-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Music
- Audio Visualization
- Video
- Generative AI
- Image Generation
- Album Art
- MCP
---
