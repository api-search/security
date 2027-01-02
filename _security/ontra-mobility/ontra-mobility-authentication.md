---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Ontra Mobility Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ontra Mobility declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ontra Mobility
provider_slug: ontra-mobility
scheme_count: 1
schemes:
- applies_to: https://www.ontramobility.com/api/mcp/v1
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dpop_signing_alg_values:
  - ES256
  - Ed25519
  - EdDSA
  flows:
    authorizationCode:
      authorizationUrl: https://www.ontramobility.com/api/oauth/auth
      refreshUrl: https://www.ontramobility.com/api/oauth/token
      tokenUrl: https://www.ontramobility.com/api/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://www.ontramobility.com/api/oauth
  jwks_uri: https://www.ontramobility.com/api/oauth/jwks
  name: ontra-oauth
  pkce:
  - S256
  pushed_authorization_request_endpoint: https://www.ontramobility.com/api/oauth/request
  registration_endpoint: https://www.ontramobility.com/api/oauth/reg
  revocation_endpoint: https://www.ontramobility.com/api/oauth/token/revocation
  scopes:
  - ontra:read
  - ontra:write
  - openid
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_jwt
  - client_secret_post
  - private_key_jwt
  - none
  type: oauth2
slug: ontra-mobility-authentication
source_filename: ontra-mobility-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://www.ontramobility.com/.well-known/oauth-protected-resource\n- https://www.ontramobility.com/.well-known/oauth-authorization-server/api/oauth\nsummary: The Ontra planning MCP resource is protected by OAuth 2.0 bearer tokens (header) issued by the Ontra authorization\n  server at https://www.ontramobility.com/api/oauth, discovered via RFC 9728 protected-resource metadata and RFC 8414 authorization-server\n  metadata.\nschemes:\n- name: ontra-oauth\n  type: oauth2\n  applies_to: https://www.ontramobility.com/api/mcp/v1\n  issuer: https://www.ontramobility.com/api/oauth\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.ontramobility.com/api/oauth/auth\n      tokenUrl: https://www.ontramobility.com/api/oauth/token\n      refreshUrl: https://www.ontramobility.com/api/oauth/token\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  registration_endpoint: https://www.ontramobility.com/api/oauth/reg\n\
  \  pushed_authorization_request_endpoint: https://www.ontramobility.com/api/oauth/request\n  revocation_endpoint: https://www.ontramobility.com/api/oauth/token/revocation\n  jwks_uri: https://www.ontramobility.com/api/oauth/jwks\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_jwt\n  - client_secret_post\n  - private_key_jwt\n  - none\n  dpop_signing_alg_values:\n  - ES256\n  - Ed25519\n  - EdDSA\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  scopes:\n  - ontra:read\n  - ontra:write\n  - openid\n  - offline_access\ndocs: null\nnote: Read from served discovery documents only; the token, registration and authorization endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/ontra-mobility/authentication/ontra-mobility-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Transit
- Transportation Planning
- Public Transit
- Mobility
- GTFS
- Artificial Intelligence
- MCP
---
