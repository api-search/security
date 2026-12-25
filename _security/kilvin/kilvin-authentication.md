---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Kilvin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kilvin secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Kilvin
provider_slug: kilvin
scheme_count: 1
schemes:
- authorizationUrl: https://desktop.kilvin.ai/api/auth/oauth2/authorize
  authorization_response_iss_parameter_supported: true
  bearer_methods:
  - header
  deviceAuthorizationUrl: https://desktop.kilvin.ai/api/auth/device/code
  dpop_signing_alg_values:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  introspectionUrl: https://desktop.kilvin.ai/api/auth/oauth2/introspect
  issuer: https://desktop.kilvin.ai/api/auth
  name: Kilvin OAuth 2.0
  observed:
  - body: Authentication required.
    status: 401
    url: https://desktop.kilvin.ai/api
  - status: 401
    url: https://desktop.kilvin.ai/api/mcp
  pkce:
    code_challenge_methods:
    - S256
  registrationUrl: https://desktop.kilvin.ai/api/auth/oauth2/register
  resources:
  - metadata: https://desktop.kilvin.ai/.well-known/oauth-protected-resource
    resource: https://desktop.kilvin.ai/api
    resource_name: Kilvin API
  - metadata: https://desktop.kilvin.ai/.well-known/oauth-protected-resource/api/mcp
    resource: https://desktop.kilvin.ai/api/mcp
    resource_name: Kilvin MCP
  response_types:
  - code
  revocationUrl: https://desktop.kilvin.ai/api/auth/oauth2/revoke
  tokenUrl: https://desktop.kilvin.ai/api/auth/oauth2/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: kilvin-authentication
source_filename: kilvin-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: https://desktop.kilvin.ai/.well-known/oauth-authorization-server\ndocs: null\nnote: Kilvin publishes no developer auth documentation and no OpenAPI. This profile is read from the provider's own\n  OAuth 2.0 protected-resource metadata (RFC 9728) and authorization-server metadata (RFC 8414), both fetched\n  with an anonymous GET (HTTP 200). No auth endpoint was called.\nsummary:\n  types:\n  - oauth2\nschemes:\n- name: Kilvin OAuth 2.0\n  type: oauth2\n  resources:\n  - resource: https://desktop.kilvin.ai/api\n    resource_name: Kilvin API\n    metadata: https://desktop.kilvin.ai/.well-known/oauth-protected-resource\n  - resource: https://desktop.kilvin.ai/api/mcp\n    resource_name: Kilvin MCP\n    metadata: https://desktop.kilvin.ai/.well-known/oauth-protected-resource/api/mcp\n  issuer: https://desktop.kilvin.ai/api/auth\n  authorizationUrl: https://desktop.kilvin.ai/api/auth/oauth2/authorize\n  tokenUrl: https://desktop.kilvin.ai/api/auth/oauth2/token\n\
  \  registrationUrl: https://desktop.kilvin.ai/api/auth/oauth2/register\n  introspectionUrl: https://desktop.kilvin.ai/api/auth/oauth2/introspect\n  revocationUrl: https://desktop.kilvin.ai/api/auth/oauth2/revoke\n  deviceAuthorizationUrl: https://desktop.kilvin.ai/api/auth/device/code\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  response_types:\n  - code\n  pkce:\n    code_challenge_methods:\n    - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  dpop_signing_alg_values:\n  - EdDSA\n  - ES256\n  - ES512\n  - PS256\n  - RS256\n  bearer_methods:\n  - header\n  authorization_response_iss_parameter_supported: true\n  dynamic_client_registration: true\n  observed:\n  - url: https://desktop.kilvin.ai/api\n    status: 401\n    body: Authentication required.\n  - url: https://desktop.kilvin.ai/api/mcp\n    status: 401\n"
source_yaml_url: https://artifacts.apis.io/kilvin/authentication/kilvin-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Artificial Intelligence
- Internal Tools
- App Hosting
- Collaboration
- Low Code
- Y Combinator
---
