---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MangaGen Authentication
name_suffix: Authentication
oauth_flows: []
overview: MangaGen declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MangaGen
provider_slug: mangagen-io
scheme_count: 1
schemes:
- applies_to: https://api.mangagen.io/api/creator/mcp/
  bearer_methods:
  - header
  description: OAuth 2.1 with dynamic client registration. The client opens a MangaGen "Connect your MangaGen account" page where the user signs in with Google ("MangaGen MCP uses Google sign-in only") and selects Connect account. Bearer token in the Authorization header.
  flows:
    authorizationCode:
      authorizationUrl: https://api.mangagen.io/api/creator/mcp/oauth/authorize/
      grant_types:
      - authorization_code
      - refresh_token
      pkce: S256
      registrationUrl: https://api.mangagen.io/api/creator/mcp/oauth/register/
      revocationUrl: https://api.mangagen.io/api/creator/mcp/oauth/revoke/
      scopes:
        mangagen:tools: Access to the MangaGen MCP tools
      tokenUrl: https://api.mangagen.io/api/creator/mcp/oauth/token/
      token_endpoint_auth_methods:
      - none
  identity_provider: Google
  name: mangagenOAuth
  type: oauth2
slug: mangagen-io-authentication
source_filename: mangagen-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://github.com/mangagen-io/mangagen-mcp\n- https://www.mangagen.io/guides/how-to-use-mangagen-mcp\n- https://api.mangagen.io/.well-known/oauth-protected-resource\n- https://api.mangagen.io/.well-known/oauth-authorization-server\ndocs: https://www.mangagen.io/guides/how-to-use-mangagen-mcp\nschemes:\n- name: mangagenOAuth\n  type: oauth2\n  applies_to: https://api.mangagen.io/api/creator/mcp/\n  description: OAuth 2.1 with dynamic client registration. The client opens a MangaGen \"Connect your MangaGen account\" page where the user signs in with Google (\"MangaGen MCP uses Google sign-in only\") and selects Connect account. Bearer token in the Authorization header.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.mangagen.io/api/creator/mcp/oauth/authorize/\n      tokenUrl: https://api.mangagen.io/api/creator/mcp/oauth/token/\n      registrationUrl: https://api.mangagen.io/api/creator/mcp/oauth/register/\n\
  \      revocationUrl: https://api.mangagen.io/api/creator/mcp/oauth/revoke/\n      pkce: S256\n      token_endpoint_auth_methods: [none]\n      grant_types: [authorization_code, refresh_token]\n      scopes:\n        mangagen:tools: Access to the MangaGen MCP tools\n  bearer_methods: [header]\n  identity_provider: Google\nnotes:\n- Endpoint values were read from the published RFC 8414 / RFC 9728 discovery documents (GET, status 200); none of the OAuth endpoints were called.\n- A browser sign-in alternative (\"Sign in with MCP\") shows a one-time code (format XXXX-XXXX) that the assistant approves; it expires after 10 minutes and works once.\n- No API keys are documented.\n"
source_yaml_url: https://artifacts.apis.io/mangagen-io/authentication/mangagen-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Generative AI
- Manga
- Comics
- Anime
- Video Generation
- MCP
---
