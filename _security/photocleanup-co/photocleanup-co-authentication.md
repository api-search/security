---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: photocleanup.co Authentication
name_suffix: Authentication
oauth_flows: []
overview: photocleanup.co declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: photocleanup.co
provider_slug: photocleanup-co
scheme_count: 2
schemes:
- description: OAuth 2.1 authorization code flow with PKCE (S256); clients register via dynamic client registration or a client ID metadata document; tokens are audience-bound to https://photocleanup.co/mcp and refreshable.
  discovery:
  - https://photocleanup.co/.well-known/oauth-protected-resource
  - https://photocleanup.co/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://photocleanup.co/api/auth/mcp/authorize
      refreshUrl: https://photocleanup.co/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://photocleanup.co/api/auth/mcp/token
  name: oauth2
  registration_endpoint: https://photocleanup.co/api/auth/mcp/register
  revocation_endpoint: https://photocleanup.co/api/auth/mcp/revoke
  type: oauth2
- description: 'Scripts and headless agents skip the browser: make a key in Settings → API keys and pass it as a bearer token. API keys are part of the Spotless and Final Sweep plans.'
  name: apiKey
  scheme: bearer
  type: http
slug: photocleanup-co-authentication
source_filename: photocleanup-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: photocleanup.co authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://photocleanup.co/mcp-server.md\ndocs: https://photocleanup.co/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.1 authorization code flow with PKCE (S256); clients register via dynamic client registration or a client ID metadata document; tokens are audience-bound to https://photocleanup.co/mcp and refreshable.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://photocleanup.co/api/auth/mcp/authorize\n      tokenUrl: https://photocleanup.co/api/auth/mcp/token\n      refreshUrl: https://photocleanup.co/api/auth/mcp/token\n      scopes:\n      - openid\n      - profile\n      - email\n      - offline_access\n  discovery:\n  - https://photocleanup.co/.well-known/oauth-protected-resource\n  - https://photocleanup.co/.well-known/oauth-authorization-server\n  registration_endpoint: https://photocleanup.co/api/auth/mcp/register\n  revocation_endpoint:\
  \ https://photocleanup.co/api/auth/mcp/revoke\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Scripts and headless agents skip the browser: make a key in Settings → API keys and pass it as a bearer token. API keys are part of the Spotless and Final Sweep plans.'\n"
source_yaml_url: https://artifacts.apis.io/photocleanup-co/authentication/photocleanup-co-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Photo Editing
- Image Processing
- Artificial Intelligence
- Real Estate
- MCP
- Object Removal
---
