---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CustomSong.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: CustomSong.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CustomSong.io
provider_slug: customsong-io
scheme_count: 2
schemes:
- applies_to: https://customsong.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://customsong.io/api/auth/mcp/authorize
      refreshUrl: https://customsong.io/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://customsong.io/api/auth/mcp/token
  name: oauth2
  note: Per the docs, the client gets a token that works only for https://customsong.io/mcp; it renews itself and can be revoked at any time.
  pkce: S256
  registration_endpoint: https://customsong.io/api/auth/mcp/register
  revocation_endpoint: https://customsong.io/api/auth/mcp/revoke
  token_audience: https://customsong.io/mcp
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- id_token_signing_alg_values_supported:
  - RS256
  issuer: https://customsong.io
  jwks_uri: https://customsong.io/api/auth/mcp/jwks
  name: openIdConnect
  type: openIdConnect
slug: customsong-io-authentication
source_filename: customsong-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CustomSong.io authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://customsong.io/mcp-server\n- https://customsong.io/.well-known/oauth-authorization-server\n- https://customsong.io/.well-known/oauth-protected-resource\ndocs: https://customsong.io/mcp-server\nsummary: The only programmatic surface is the remote MCP server at https://customsong.io/mcp, which uses OAuth 2.x authorization code with PKCE; the docs state that API keys do not exist (\"API keys don't exist here for now\"), and an sk_ key sent as a header is rejected with a 401.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://customsong.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://customsong.io/api/auth/mcp/authorize\n      tokenUrl: https://customsong.io/api/auth/mcp/token\n      refreshUrl: https://customsong.io/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  registration_endpoint: https://customsong.io/api/auth/mcp/register\n\
  \  client_id_metadata_document_supported: true\n  revocation_endpoint: https://customsong.io/api/auth/mcp/revoke\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  bearer_methods: [header]\n  token_audience: https://customsong.io/mcp\n  note: Per the docs, the client gets a token that works only for https://customsong.io/mcp; it renews itself and can be revoked at any time.\n- name: openIdConnect\n  type: openIdConnect\n  issuer: https://customsong.io\n  jwks_uri: https://customsong.io/api/auth/mcp/jwks\n  id_token_signing_alg_values_supported: [RS256]\n"
source_yaml_url: https://artifacts.apis.io/customsong-io/authentication/customsong-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Music
- Generative AI
- Songs
- Gifts
- MCP
- OAuth
---
