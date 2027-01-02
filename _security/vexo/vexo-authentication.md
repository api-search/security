---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vexo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vexo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vexo
provider_slug: vexo
scheme_count: 1
schemes:
- access_token_lifetime: 1 hour
  authorization_url: https://api.vexoai.com/oauth/authorize
  bearer_methods:
  - header
  client_authentication: none (public clients)
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.vexoai.com
  name: oauth2
  pkce: S256 (required)
  refresh_token_lifetime: 90 days
  registration_url: https://api.vexoai.com/oauth/register
  revocation_url: https://api.vexoai.com/oauth/revoke
  scopes:
  - vexo:read
  - vexo:apps
  token_url: https://api.vexoai.com/oauth/token
  type: oauth2
slug: vexo-authentication
source_filename: vexo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.vexoai.com/docs\n- https://api.vexoai.com/.well-known/oauth-authorization-server\n- https://api.vexoai.com/.well-known/oauth-protected-resource\ndocs: https://www.vexoai.com/docs\nsummary: OAuth 2.1 protected resource. Person-approved authorization code flow with mandatory PKCE (S256), public clients, dynamic client registration (RFC 7591), token revocation (RFC 7009), and issuer\n  verification in the authorization response (RFC 9207). Bearer tokens in the Authorization header only.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://api.vexoai.com/oauth/authorize\n  token_url: https://api.vexoai.com/oauth/token\n  registration_url: https://api.vexoai.com/oauth/register\n  revocation_url: https://api.vexoai.com/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce: S256 (required)\n  client_authentication: none (public clients)\n  access_token_lifetime:\
  \ 1 hour\n  refresh_token_lifetime: 90 days\n  bearer_methods:\n  - header\n  issuer: https://api.vexoai.com\n  scopes:\n  - vexo:read\n  - vexo:apps\n"
source_yaml_url: https://artifacts.apis.io/vexo/authentication/vexo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Wearables
- AI Assistant
- Memory
- MCP
- Conversation Intelligence
- OAuth
---
