---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ChangeBackground.org Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChangeBackground.org declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ChangeBackground.org
provider_slug: changebackground-org
scheme_count: 2
schemes:
- flows:
    authorizationCode:
      authorizationUrl: https://changebackground.org/api/auth/mcp/authorize
      refreshUrl: https://changebackground.org/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://changebackground.org/api/auth/mcp/token
  metadata:
  - https://changebackground.org/.well-known/oauth-protected-resource
  - https://changebackground.org/.well-known/oauth-authorization-server
  name: oauth2
  note: 'Docs: "The assistant receives a token that only works on https://changebackground.org/mcp; it refreshes itself and you can revoke it whenever you like."'
  pkce: S256
  registration: Client ID Metadata Document or dynamic client registration
  type: oauth2
- header: Authorization
  in: header
  name: apiKey
  note: 'Docs: "Put a key from Settings → API keys in a bearer Authorization header instead of using OAuth." A key whose plan has no API access gets 403.'
  scheme: bearer
  type: http
slug: changebackground-org-authentication
source_filename: changebackground-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ChangeBackground.org authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://changebackground.org/mcp-server.md\ndocs: https://changebackground.org/mcp-server\nsummary: The MCP server at https://changebackground.org/mcp accepts an OAuth 2.0 access token (authorization code + PKCE, advertised through RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata) or an API key created under Settings → API keys, sent as a bearer token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://changebackground.org/api/auth/mcp/authorize\n      tokenUrl: https://changebackground.org/api/auth/mcp/token\n      refreshUrl: https://changebackground.org/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  registration: Client ID Metadata Document or dynamic client registration\n  metadata:\n  - https://changebackground.org/.well-known/oauth-protected-resource\n\
  \  - https://changebackground.org/.well-known/oauth-authorization-server\n  note: 'Docs: \"The assistant receives a token that only works on https://changebackground.org/mcp; it refreshes itself and you can revoke it whenever you like.\"'\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  note: 'Docs: \"Put a key from Settings → API keys in a bearer Authorization header instead of using OAuth.\" A key whose plan has no API access gets 403.'\n"
source_yaml_url: https://artifacts.apis.io/changebackground-org/authentication/changebackground-org-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Image Editing
- Background Removal
- Photo Editing
- Generative AI
- MCP
- Product Photography
---
