---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PhotoAnimation.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: PhotoAnimation.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PhotoAnimation.io
provider_slug: photoanimation-io
scheme_count: 2
schemes:
- applies_to: https://photoanimation.io/mcp
  authorization_url: https://photoanimation.io/api/auth/mcp/authorize
  flows:
  - authorizationCode
  issuer: https://photoanimation.io
  name: OAuth 2.1 (MCP)
  note: The token works only for https://photoanimation.io/mcp, renews itself and can be revoked in settings (per the docs).
  pkce: S256
  registration: dynamic client registration or client ID metadata document
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_url: https://photoanimation.io/api/auth/mcp/token
  type: oauth2
- applies_to: https://photoanimation.io/mcp
  name: API key bearer
  note: '"Running a script or a headless agent with no browser? Make a key in Settings -> API keys and send it as a bearer token. API keys come with any plan whose pricing card shows API access." A key on a plan without API access gets a 403.'
  scheme: bearer
  type: http
slug: photoanimation-io-authentication
source_filename: photoanimation-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://photoanimation.io/mcp-server\n- https://photoanimation.io/.well-known/oauth-authorization-server\n- https://photoanimation.io/.well-known/oauth-protected-resource\ndocs: https://photoanimation.io/mcp-server\nschemes:\n- name: OAuth 2.1 (MCP)\n  type: oauth2\n  flows:\n  - authorizationCode\n  pkce: S256\n  issuer: https://photoanimation.io\n  authorization_url: https://photoanimation.io/api/auth/mcp/authorize\n  token_url: https://photoanimation.io/api/auth/mcp/token\n  registration: dynamic client registration or client ID metadata document\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  applies_to: https://photoanimation.io/mcp\n  note: The token works only for https://photoanimation.io/mcp, renews itself and can be revoked in settings (per\n    the docs).\n- name: API key bearer\n  type: http\n  scheme: bearer\n  applies_to: https://photoanimation.io/mcp\n  note: '\"Running a script or a\
  \ headless agent with no browser? Make a key in Settings -> API keys and send it as\n    a bearer token. API keys come with any plan whose pricing card shows API access.\" A key on a plan without API\n    access gets a 403.'\nsummary:\n  non_interactive: true\n  interactive: OAuth 2.1 PKCE consent in the browser\n"
source_yaml_url: https://artifacts.apis.io/photoanimation-io/authentication/photoanimation-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Photo Restoration
- Image Animation
- Artificial Intelligence
- Generative Video
- MCP
- Family History
---
