---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: aiedit.pictures Authentication
name_suffix: Authentication
oauth_flows: []
overview: aiedit.pictures declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: aiedit.pictures
provider_slug: aiedit-pictures
scheme_count: 2
schemes:
- authorization_url: https://aiedit.pictures/api/auth/mcp/authorize
  description: OAuth 2.1 sign-in with consent screen; the token is issued for https://aiedit.pictures/mcp only, renewed automatically and revocable from settings.
  flows:
  - authorization_code
  name: oauth2
  pkce: S256
  refresh: true
  registration: 'dynamic client registration (registration_endpoint) or client ID metadata document (client_id_metadata_document_supported: true)'
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_audience: https://aiedit.pictures/mcp
  token_url: https://aiedit.pictures/api/auth/mcp/token
  type: oauth2
- description: For a script or a headless agent, create a key under Settings → API keys and send it as a bearer token. Keys are part of Holiday Roll, Family Archive and the club plans.
  header: Authorization
  in: header
  name: apiKey
  non_interactive: true
  scheme: bearer
  type: http
slug: aiedit-pictures-authentication
source_filename: aiedit-pictures-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aiedit.pictures/mcp-server.md\n- https://aiedit.pictures/.well-known/oauth-authorization-server\n- https://aiedit.pictures/.well-known/oauth-protected-resource\ndocs: https://aiedit.pictures/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://aiedit.pictures/api/auth/mcp/authorize\n  token_url: https://aiedit.pictures/api/auth/mcp/token\n  registration: 'dynamic client registration (registration_endpoint) or client ID metadata document (client_id_metadata_document_supported: true)'\n  refresh: true\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  token_audience: https://aiedit.pictures/mcp\n  description: OAuth 2.1 sign-in with consent screen; the token is issued for https://aiedit.pictures/mcp only, renewed automatically and revocable from settings.\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n \
  \ header: Authorization\n  description: For a script or a headless agent, create a key under Settings → API keys and send it as a bearer token. Keys are part of Holiday Roll, Family Archive and the club plans.\n  non_interactive: true\nsummary:\n  primary: oauth2\n  non_interactive: API key as bearer token (paid plans only)\n"
source_yaml_url: https://artifacts.apis.io/aiedit-pictures/authentication/aiedit-pictures-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Image Editing
- Photo Editing
- Object Removal
- MCP
- Generative AI
---
