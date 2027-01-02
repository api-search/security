---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Veria Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veria Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Veria Labs
provider_slug: veria-labs
scheme_count: 2
schemes:
- applies_to:
  - https://veria.dev/api/mcp
  flows:
  - authorization_code
  - client_credentials
  - refresh_token
  metadata:
    authorization_endpoint: https://veria.dev/api/auth/oauth2/authorize
    code_challenge_methods_supported:
    - S256
    grant_types_supported:
    - authorization_code
    - client_credentials
    - refresh_token
    introspection_endpoint: https://veria.dev/api/auth/oauth2/introspect
    issuer: https://veria.dev
    jwks_uri: https://veria.dev/api/auth/jwks
    registration_endpoint: https://veria.dev/api/auth/oauth2/register
    response_types_supported:
    - code
    revocation_endpoint: https://veria.dev/api/auth/oauth2/revoke
    token_endpoint: https://veria.dev/api/auth/oauth2/token
    token_endpoint_auth_methods_supported:
    - none
    - client_secret_basic
    - client_secret_post
    - private_key_jwt
  name: veria-oauth2
  type: oauth2
- name: veria-oidc
  openIdConnectUrl: https://veria.dev/.well-known/openid-configuration
  type: openIdConnect
slug: veria-labs-authentication
source_filename: veria-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://veria.dev/.well-known/oauth-authorization-server\nsummary: The Veria console (veria.dev) publishes OAuth 2.0 authorization-server and OpenID Connect discovery metadata, and an OAuth protected-resource document naming its MCP endpoint https://veria.dev/api/mcp, which accepts Bearer tokens in the Authorization header. Values below are copied from the served metadata; no endpoint was called.\nschemes:\n- name: veria-oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  metadata:\n    issuer: https://veria.dev\n    authorization_endpoint: https://veria.dev/api/auth/oauth2/authorize\n    token_endpoint: https://veria.dev/api/auth/oauth2/token\n    jwks_uri: https://veria.dev/api/auth/jwks\n    registration_endpoint: https://veria.dev/api/auth/oauth2/register\n    introspection_endpoint: https://veria.dev/api/auth/oauth2/introspect\n    revocation_endpoint: https://veria.dev/api/auth/oauth2/revoke\n\
  \    grant_types_supported:\n    - authorization_code\n    - client_credentials\n    - refresh_token\n    response_types_supported:\n    - code\n    token_endpoint_auth_methods_supported:\n    - none\n    - client_secret_basic\n    - client_secret_post\n    - private_key_jwt\n    code_challenge_methods_supported:\n    - S256\n  applies_to:\n  - https://veria.dev/api/mcp\n- name: veria-oidc\n  type: openIdConnect\n  openIdConnectUrl: https://veria.dev/.well-known/openid-configuration\n"
source_yaml_url: https://artifacts.apis.io/veria-labs/authentication/veria-labs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Security
- Penetration Testing
- Artificial Intelligence
- Vulnerability Management
- Application Security
---
