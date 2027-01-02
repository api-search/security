---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lyriai.net Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lyriai.net declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lyriai.net
provider_slug: lyriai-net
scheme_count: 2
schemes:
- authorization_endpoint: https://lyriai.net/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: lyriai-oauth
  note: Endpoints read from the published authorization-server metadata; none were called.
  pkce: S256
  registration_endpoint: https://lyriai.net/api/auth/mcp/register
  resource: https://lyriai.net/mcp
  revocation_endpoint: https://lyriai.net/api/auth/mcp/revoke
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://lyriai.net/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- id_token_signing_alg:
  - RS256
  name: openid-connect
  openIdConnectUrl: https://lyriai.net/.well-known/openid-configuration
  type: openIdConnect
slug: lyriai-net-authentication
source_filename: lyriai-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://lyriai.net/mcp-server\n- https://lyriai.net/.well-known/oauth-authorization-server\n- https://lyriai.net/.well-known/oauth-protected-resource\ndocs: https://lyriai.net/mcp-server\nsummary: 'OAuth 2.0 authorization code with PKCE (S256) is the only machine access path; the provider states it issues no API keys. Applies to the remote MCP server at https://lyriai.net/mcp.'\nschemes:\n- name: lyriai-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_endpoint: https://lyriai.net/api/auth/mcp/authorize\n  token_endpoint: https://lyriai.net/api/auth/mcp/token\n  revocation_endpoint: https://lyriai.net/api/auth/mcp/revoke\n  registration_endpoint: https://lyriai.net/api/auth/mcp/register\n  client_id_metadata_document_supported: true\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  scopes: [openid, profile,\
  \ email, offline_access]\n  bearer_methods: [header]\n  resource: https://lyriai.net/mcp\n  note: Endpoints read from the published authorization-server metadata; none were called.\n- name: openid-connect\n  type: openIdConnect\n  openIdConnectUrl: https://lyriai.net/.well-known/openid-configuration\n  id_token_signing_alg: [RS256]\napi_keys:\n  supported: false\n  evidence: 'https://lyriai.net/mcp-server: \"The station has no API keys. Every assistant connects with OAuth instead\"'\n"
source_yaml_url: https://artifacts.apis.io/lyriai-net/authentication/lyriai-net-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Music
- Music Generation
- Generative AI
- Audio
- MCP
- Background Music
---
