---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VideoToAnime Authentication
name_suffix: Authentication
oauth_flows: []
overview: VideoToAnime declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VideoToAnime
provider_slug: videotoanime-ai
scheme_count: 2
schemes:
- discovery:
  - https://videotoanime.ai/.well-known/oauth-protected-resource
  - https://videotoanime.ai/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://videotoanime.ai/api/auth/mcp/authorize
      refreshUrl: https://videotoanime.ai/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://videotoanime.ai/api/auth/mcp/token
  name: oauth2
  note: 'Docs: "The app gets a token that only opens https://videotoanime.ai/mcp."'
  pkce: S256
  registration: Client ID Metadata Document or dynamic registration (https://videotoanime.ai/api/auth/mcp/register)
  revocation_endpoint: https://videotoanime.ai/api/auth/mcp/revoke
  scope_of_use: MCP server https://videotoanime.ai/mcp
  type: oauth2
- format: Bearer sk_…
  header: Authorization
  in: header
  name: apiKey
  note: 'Docs: "Scripts and headless agents can skip OAuth and send a key from Settings → API keys as Authorization: Bearer sk_…. Keys work on plans that include API access (Ultimate, or the Business team plan)."'
  scheme: bearer
  type: http
slug: videotoanime-ai-authentication
source_filename: videotoanime-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: VideoToAnime authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://videotoanime.ai/mcp-server\ndocs: https://videotoanime.ai/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  scope_of_use: MCP server https://videotoanime.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://videotoanime.ai/api/auth/mcp/authorize\n      tokenUrl: https://videotoanime.ai/api/auth/mcp/token\n      refreshUrl: https://videotoanime.ai/api/auth/mcp/token\n      scopes:\n      - openid\n      - profile\n      - email\n      - offline_access\n  pkce: S256\n  registration: Client ID Metadata Document or dynamic registration (https://videotoanime.ai/api/auth/mcp/register)\n  revocation_endpoint: https://videotoanime.ai/api/auth/mcp/revoke\n  discovery:\n  - https://videotoanime.ai/.well-known/oauth-protected-resource\n  - https://videotoanime.ai/.well-known/oauth-authorization-server\n  note: 'Docs: \"The app gets a token that only opens https://videotoanime.ai/mcp.\"\
  '\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer sk_…\n  note: 'Docs: \"Scripts and headless agents can skip OAuth and send a key from Settings → API keys as Authorization:\n    Bearer sk_…. Keys work on plans that include API access (Ultimate, or the Business team plan).\"'\n"
source_yaml_url: https://artifacts.apis.io/videotoanime-ai/authentication/videotoanime-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video Generation
- Anime
- Generative AI
- Image Generation
- AI Video
- MCP
- Creative Tools
---
