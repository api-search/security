---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Schemas.Pub Authentication
name_suffix: Authentication
oauth_flows: []
overview: Schemas.Pub declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Schemas.Pub
provider_slug: schemas-pub
scheme_count: 2
schemes:
- applies_to: https://schemas.pub/api
  description: API key in the Authorization header using the Bearer scheme.
  name: apiKeyBearer
  scheme: bearer
  type: http
- applies_to: https://schemas.pub/mcp/
  authorization_endpoint: https://schemas.pub/oauth/authorize/
  grant_types:
  - authorization_code
  - implicit
  - password
  - client_credentials
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://schemas.pub
  name: oauth2
  pkce:
  - plain
  - S256
  registration_endpoint: https://schemas.pub/oauth/register/
  revocation_endpoint: https://schemas.pub/oauth/revoke_token/
  scopes:
  - mcp
  token_endpoint: https://schemas.pub/oauth/token/
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: schemas-pub-authentication
source_filename: schemas-pub-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: searched\nsource:\n- https://schemas.pub/docs/api\n- https://github.com/dtinit/schemaindex/blob/main/core/templates/core/docs/api.html\n- https://schemas.pub/.well-known/oauth-authorization-server\n- https://schemas.pub/.well-known/oauth-protected-resource\ndocs: https://schemas.pub/docs/api\nsummary:\n  rest: >-\n    Every REST method requires an API key sent as \"Authorization: Bearer <API key>\"; keys are created\n    from a Schemas.Pub account. Unauthenticated calls return 401 {\"error\":{\"code\":401,\"message\":\"Missing API Key\"}}.\n  mcp: The MCP server is an OAuth 2.0 protected resource (RFC 9728) whose authorization server is https://schemas.pub.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  applies_to: https://schemas.pub/api\n  description: API key in the Authorization header using the Bearer scheme.\n- name: oauth2\n  type: oauth2\n  applies_to: https://schemas.pub/mcp/\n  issuer: https://schemas.pub\n  authorization_endpoint:\
  \ https://schemas.pub/oauth/authorize/\n  token_endpoint: https://schemas.pub/oauth/token/\n  revocation_endpoint: https://schemas.pub/oauth/revoke_token/\n  registration_endpoint: https://schemas.pub/oauth/register/\n  grant_types: [authorization_code, implicit, password, client_credentials, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  pkce: [plain, S256]\n  token_endpoint_auth_methods: [client_secret_post, client_secret_basic]\n  scopes: [mcp]\n"
source_yaml_url: https://artifacts.apis.io/schemas-pub/authentication/schemas-pub-authentication.yml
summary_line: 2 schemes
tags:
- Schema
- JSON Schema
- Schema Registry
- Data Portability
- Interoperability
- Data Standards
- MCP
- Persistent Identifiers
---
