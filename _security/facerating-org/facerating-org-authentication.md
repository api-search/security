---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FaceRating.org Authentication
name_suffix: Authentication
oauth_flows: []
overview: FaceRating.org declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FaceRating.org
provider_slug: facerating-org
scheme_count: 2
schemes:
- authorization_url: https://facerating.org/api/auth/mcp/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  note: OAuth 2.1 with consent screen; token is audience-bound to https://facerating.org/mcp and renews itself; user can revoke it.
  pkce: S256
  registration_url: https://facerating.org/api/auth/mcp/register
  revocation_url: https://facerating.org/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_url: https://facerating.org/api/auth/mcp/token
  type: oauth2
- name: API key
  note: For scripts and agents with no browser, create a key under Settings -> API keys and send it as a bearer header. Keys unlock once you hold any paid plan or credit pack.
  scheme: bearer
  type: http
slug: facerating-org-authentication
source_filename: facerating-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://facerating.org/mcp-server\n- https://facerating.org/.well-known/oauth-authorization-server\n- https://facerating.org/.well-known/oauth-protected-resource\ndocs: https://facerating.org/mcp-server\napplies_to: https://facerating.org/mcp\nschemes:\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://facerating.org/api/auth/mcp/authorize\n  token_url: https://facerating.org/api/auth/mcp/token\n  revocation_url: https://facerating.org/api/auth/mcp/revoke\n  registration_url: https://facerating.org/api/auth/mcp/register\n  scopes: [openid, profile, email, offline_access]\n  grant_types: [authorization_code, refresh_token]\n  note: OAuth 2.1 with consent screen; token is audience-bound to https://facerating.org/mcp and renews itself; user can revoke it.\n- type: http\n  scheme: bearer\n  name: API key\n  note: \"For scripts and agents with no browser, create a key under Settings -> API\
  \ keys and send it as a bearer header. Keys unlock once you hold any paid plan or credit pack.\"\nsummary:\n  non_interactive: true\n  non_interactive_note: API key bearer tokens, on paid plans and packs only.\n"
source_yaml_url: https://artifacts.apis.io/facerating-org/authentication/facerating-org-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Computer Vision
- Face Analysis
- MCP
- Consumer
- Image Generation
---
