---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mandible Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mandible declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mandible
provider_slug: mandible-io
scheme_count: 1
schemes:
- access_token_lifetime_seconds: 3600
  authorization_url: https://api.mandible.io/sso/oauth/authorize
  bearer_methods:
  - header
  client_registration:
  - client_id_metadata_document
  - dynamic_client_registration (deprecated, supported)
  - pre_registered
  code_challenge_methods:
  - S256
  flow: OAuth 2.1 authorization code + PKCE (S256), with refresh tokens
  grant_types:
  - authorization_code
  - refresh_token
  introspection_url: https://api.mandible.io/sso/oauth/introspect
  name: oauth2
  refresh_token_idle_days: 14
  refresh_token_lifetime_days: 30
  refresh_token_rotation: Single use; reuse of a refresh token is treated as theft and revokes the grant; no grace window.
  resource_parameter: https://api.mandible.io/mcp
  revocation_url: https://api.mandible.io/sso/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  token_url: https://api.mandible.io/sso/oauth/token
  type: oauth2
slug: mandible-io-authentication
source_filename: mandible-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.mandible.io/docs/mcp\ndocs: https://api.mandible.io/docs/mcp\nname: Mandible authentication\nsurface: Mandible MCP server (https://api.mandible.io/mcp)\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: OAuth 2.1 authorization code + PKCE (S256), with refresh tokens\n  authorization_url: https://api.mandible.io/sso/oauth/authorize\n  token_url: https://api.mandible.io/sso/oauth/token\n  revocation_url: https://api.mandible.io/sso/oauth/revoke\n  introspection_url: https://api.mandible.io/sso/oauth/introspect\n  code_challenge_methods: [S256]\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none, client_secret_post]\n  bearer_methods: [header]\n  resource_parameter: https://api.mandible.io/mcp\n  client_registration:\n  - client_id_metadata_document\n  - dynamic_client_registration (deprecated, supported)\n  - pre_registered\n  access_token_lifetime_seconds: 3600\n  refresh_token_lifetime_days:\
  \ 30\n  refresh_token_idle_days: 14\n  refresh_token_rotation: Single use; reuse of a refresh token is treated as theft and revokes the grant; no grace window.\ndiscovery:\n  protected_resource_metadata: https://api.mandible.io/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://api.mandible.io/.well-known/oauth-authorization-server\nnote: Read from the provider's published MCP docs JSON and its OAuth discovery documents (both GET 200 on 2026-12-25). No auth, token or registration endpoint was called. There is no API-key scheme; access is per-member delegated consent only.\n"
source_yaml_url: https://artifacts.apis.io/mandible-io/authentication/mandible-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Dental
- Healthcare
- Continuing Education
- Credentialing
- Professional Network
- Artificial Intelligence
- Model Context Protocol
---
