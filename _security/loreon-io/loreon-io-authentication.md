---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Loreon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Loreon declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Loreon
provider_slug: loreon-io
scheme_count: 2
schemes:
- applies_to: https://loreon.io/mcp
  bearer_methods:
  - header
  dpop_signing_alg_values:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  dynamic_client_registration: https://loreon.io/api/auth/oauth2/register
  flows:
    authorizationCode:
      authorizationUrl: https://loreon.io/api/auth/oauth2/authorize
      refreshUrl: https://loreon.io/api/auth/oauth2/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://loreon.io/api/auth/oauth2/token
  name: loreonOAuth
  pkce: S256
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
- name: openIdConnect
  note: Issuer https://loreon.io advertises openid scope, userinfo, jwks and EdDSA-signed ID tokens in its RFC 8414 metadata.
  openIdConnectUrl: https://loreon.io/.well-known/oauth-authorization-server
  type: openIdConnect
slug: loreon-io-authentication
source_filename: loreon-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://loreon.io/docs/ai-agents\n- https://loreon.io/.well-known/oauth-authorization-server\n- https://loreon.io/.well-known/oauth-protected-resource/mcp\ndocs: https://loreon.io/docs/ai-agents\nsummary: The only programmatic surface, the remote MCP server at https://loreon.io/mcp, uses OAuth 2.0 authorization code with PKCE (S256) and bearer tokens in the Authorization header; no API keys are issued (\"There is no key to copy\").\nschemes:\n- name: loreonOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://loreon.io/api/auth/oauth2/authorize\n      tokenUrl: https://loreon.io/api/auth/oauth2/token\n      refreshUrl: https://loreon.io/api/auth/oauth2/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  dynamic_client_registration: https://loreon.io/api/auth/oauth2/register\n  token_endpoint_auth_methods: [none, client_secret_basic, client_secret_post, private_key_jwt]\n\
  \  bearer_methods: [header]\n  dpop_signing_alg_values: [EdDSA, ES256, ES512, PS256, RS256]\n  applies_to: https://loreon.io/mcp\n- name: openIdConnect\n  type: openIdConnect\n  openIdConnectUrl: https://loreon.io/.well-known/oauth-authorization-server\n  note: Issuer https://loreon.io advertises openid scope, userinfo, jwks and EdDSA-signed ID tokens in its RFC 8414 metadata.\n"
source_yaml_url: https://artifacts.apis.io/loreon-io/authentication/loreon-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video Production
- Content Creation
- Media Management
- MCP
- Game Development
- YouTube
---
