---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: getmini.games Authentication
name_suffix: Authentication
oauth_flows: []
overview: getmini.games declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: getmini.games
provider_slug: getmini-games
scheme_count: 1
schemes:
- audience: https://getmini.games/mcp
  authorization_url: https://getmini.games/api/auth/mcp/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  note: Endpoint URLs read from the published authorization-server metadata document; none were called.
  pkce: S256
  registration:
  - client_id_metadata_document
  - dynamic_client_registration
  revocation_url: https://getmini.games/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_url: https://getmini.games/api/auth/mcp/token
  type: oauth2
slug: getmini-games-authentication
source_filename: getmini-games-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://getmini.games/mcp-server\n- https://getmini.games/.well-known/oauth-authorization-server\ndocs: https://getmini.games/mcp-server\nsummary: The only programmatic surface (the MCP server) uses OAuth 2.x authorization code with PKCE; clients register\n  via a Client ID Metadata Document or dynamic client registration. There are no API keys.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://getmini.games/api/auth/mcp/authorize\n  token_url: https://getmini.games/api/auth/mcp/token\n  revocation_url: https://getmini.games/api/auth/mcp/revoke\n  registration:\n  - client_id_metadata_document\n  - dynamic_client_registration\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  audience: https://getmini.games/mcp\n  bearer_methods:\n  - header\n  note: Endpoint URLs read from the published\
  \ authorization-server metadata document; none were called.\napi_keys:\n  supported: false\n  quote: There are no API keys yet. All clients sign in with OAuth, which Claude, ChatGPT, Cursor, VS Code, Codex\n    and Windsurf each handle.\n"
source_yaml_url: https://artifacts.apis.io/getmini-games/authentication/getmini-games-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Games
- Generative AI
- AI Game Maker
- HTML5
- MCP
- No-Code
---
