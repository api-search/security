---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Indie Affiliate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Indie Affiliate declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Indie Affiliate
provider_slug: indieaffiliate-io
scheme_count: 2
schemes:
- applies_to: https://indieaffiliate.io/mcp
  description: The public directory MCP server is free and "this address needs no sign-in" (https://indieaffiliate.io/mcp-server). programs.json / programs.csv are also unauthenticated static files.
  id: none
  type: none
- applies_to: https://indieaffiliate.io/mcp/owner
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  description: 'Sign-in: OAuth. The person signs in with a code sent to their email and chooses Allow. There is no API key, so never ask for one.'
  discovery:
    authorization_server_metadata: https://indieaffiliate.io/.well-known/oauth-authorization-server
    protected_resource_metadata: https://indieaffiliate.io/.well-known/oauth-protected-resource/mcp/owner
  dpop_signing_alg_values:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  flows:
    authorizationCode:
      authorizationUrl: https://indieaffiliate.io/api/auth/oauth2/authorize
      pkce: S256
      refresh: true
      tokenUrl: https://indieaffiliate.io/api/auth/oauth2/token
  grant_types:
  - authorization_code
  - refresh_token
  id: oauth2
  scopes:
  - programs:read
  - programs:write
  - interviews:write
  - offline_access
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: indieaffiliate-io-authentication
source_filename: indieaffiliate-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Indie Affiliate authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://indieaffiliate.io/mcp.md\ndocs: https://indieaffiliate.io/mcp.md\nschemes:\n- id: none\n  type: none\n  applies_to: https://indieaffiliate.io/mcp\n  description: The public directory MCP server is free and \"this address needs no sign-in\" (https://indieaffiliate.io/mcp-server). programs.json / programs.csv are also unauthenticated static files.\n- id: oauth2\n  type: oauth2\n  applies_to: https://indieaffiliate.io/mcp/owner\n  description: \"Sign-in: OAuth. The person signs in with a code sent to their email and chooses Allow. There is no API key, so never ask for one.\"\n  flows:\n    authorizationCode:\n      authorizationUrl: https://indieaffiliate.io/api/auth/oauth2/authorize\n      tokenUrl: https://indieaffiliate.io/api/auth/oauth2/token\n      pkce: S256\n      refresh: true\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none, client_secret_basic,\
  \ client_secret_post, private_key_jwt]\n  client_id_metadata_document_supported: true\n  bearer_methods: [header]\n  dpop_signing_alg_values: [EdDSA, ES256, ES512, PS256, RS256]\n  discovery:\n    protected_resource_metadata: https://indieaffiliate.io/.well-known/oauth-protected-resource/mcp/owner\n    authorization_server_metadata: https://indieaffiliate.io/.well-known/oauth-authorization-server\n  scopes: [programs:read, programs:write, interviews:write, offline_access]\nnote: OAuth details read from the published RFC 9728 / RFC 8414 metadata documents (GET, 200). No token, authorize or login endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/indieaffiliate-io/authentication/indieaffiliate-io-authentication.yml
summary_line: 2 schemes
tags:
- Affiliate Marketing
- Affiliate Programs
- Directory
- Indie Software
- Software-as-a-Service
- MCP
- Creator Economy
---
