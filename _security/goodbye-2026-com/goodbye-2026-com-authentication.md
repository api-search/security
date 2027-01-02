---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Goodbye 2026, Hello 2027 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Goodbye 2026, Hello 2027 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Goodbye 2026, Hello 2027
provider_slug: goodbye-2026-com
scheme_count: 2
schemes:
- description: OAuth 2.1 with PKCE and a consent screen; authorization server discovered via /.well-known/oauth-protected-resource.
  metadata: https://goodbye-2026.com/.well-known/oauth-authorization-server
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
- description: API key created at https://goodbye-2026.com/settings/apikeys sent as a bearer token.
  scheme: bearer
  type: http
slug: goodbye-2026-com-authentication
source_filename: goodbye-2026-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Goodbye 2026 authentication\ngenerated: '2026-12-21'\nmethod: searched\nsource: https://goodbye-2026.com/mcp-server.md\ndocs: https://goodbye-2026.com/mcp-server\nschemes:\n- type: oauth2\n  description: OAuth 2.1 with PKCE and a consent screen; authorization server discovered via /.well-known/oauth-protected-resource.\n  metadata: https://goodbye-2026.com/.well-known/oauth-authorization-server\n  scopes: [openid, profile, email, offline_access]\n- type: http\n  scheme: bearer\n  description: API key created at https://goodbye-2026.com/settings/apikeys sent as a bearer token.\napplies_to: https://goodbye-2026.com/mcp\n"
source_yaml_url: https://artifacts.apis.io/goodbye-2026-com/authentication/goodbye-2026-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Video
- Photos
- Generation
- MCP
---
