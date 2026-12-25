---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Estuarine mapping Authentication
name_suffix: Authentication
oauth_flows: []
overview: Estuarine mapping declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Estuarine mapping
provider_slug: estuarinemapping-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  client_id_metadata_document_supported: true
  description: You connect through OAuth 2.1 with PKCE. The first time your AI lists your maps, it asks you to connect your account, and you sign in with your email address and password.
  dpop_signing_alg_values_supported:
  - ES256
  - Ed25519
  - EdDSA
  dynamic_client_registration: https://www.estuarinemapping.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://www.estuarinemapping.io/oauth/authorize
      refreshUrl: https://www.estuarinemapping.io/oauth/token
      scopes:
        maps: Access to the person's maps (Read my maps / Change my maps consent checkboxes)
        offline_access: Refresh tokens
        openid: OpenID Connect sign-in
      tokenUrl: https://www.estuarinemapping.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  jwks_uri: https://www.estuarinemapping.io/oauth/jwks
  name: oauth2
  openIdConnect:
    id_token_signing_alg: RS256
    issuer: https://www.estuarinemapping.io
  pkce:
    code_challenge_methods:
    - S256
    required: true
  protected_resource_metadata: https://www.estuarinemapping.io/.well-known/oauth-protected-resource
  required_for:
  - list_my_maps
  - reading or changing maps in the person's account
  revocation_endpoint: https://www.estuarinemapping.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: estuarinemapping-io-authentication
source_filename: estuarinemapping-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Estuarine mapping authentication\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://www.estuarinemapping.io/.well-known/oauth-authorization-server\ndocs: https://www.estuarinemapping.io/compliance\nnote: The provider publishes no OpenAPI; this profile covers the remote MCP server (https://www.estuarinemapping.io/mcp), read from its RFC 9728 protected-resource metadata, its RFC 8414 authorization-server metadata (both HTTP 200 on 2026-12-25) and the docs. Auth endpoints were read from metadata only, never called.\nanonymous_access:\n  description: Drawing maps, opening them and changing them from their links work without an account.\n  tools: [get_guide, get_syntax, draw_map, open_map, change_map]\n  source: https://www.estuarinemapping.io/llms.txt\nschemes:\n- name: oauth2\n  type: oauth2\n  description: You connect through OAuth 2.1 with PKCE. The first time your AI lists your maps, it asks you to connect your account, and you sign in with your email address and\
  \ password.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.estuarinemapping.io/oauth/authorize\n      tokenUrl: https://www.estuarinemapping.io/oauth/token\n      refreshUrl: https://www.estuarinemapping.io/oauth/token\n      scopes:\n        maps: Access to the person's maps (Read my maps / Change my maps consent checkboxes)\n        openid: OpenID Connect sign-in\n        offline_access: Refresh tokens\n  pkce: {required: true, code_challenge_methods: [S256]}\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none]\n  dynamic_client_registration: https://www.estuarinemapping.io/oauth/register\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://www.estuarinemapping.io/oauth/revoke\n  jwks_uri: https://www.estuarinemapping.io/oauth/jwks\n  dpop_signing_alg_values_supported: [ES256, Ed25519, EdDSA]\n  bearer_methods: [header]\n  openIdConnect: {issuer: https://www.estuarinemapping.io, id_token_signing_alg:\
  \ RS256}\n  protected_resource_metadata: https://www.estuarinemapping.io/.well-known/oauth-protected-resource\n  required_for: [list_my_maps, reading or changing maps in the person's account]\n"
source_yaml_url: https://artifacts.apis.io/estuarinemapping-io/authentication/estuarinemapping-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Estuarine Mapping
- Mapping
- Collaboration
- Visualization
- MCP
- Cynefin
---
