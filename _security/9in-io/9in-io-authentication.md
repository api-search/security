---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 9in-io-sessions-api-openapi.yml
  format: yaml
  label: 9in Sessions API
  slug: 9in-io-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/9in-io/openapi/9in-io-sessions-api-openapi.yml
- filename: 9in-io-users-api-openapi.yml
  format: yaml
  label: 9in Users API
  slug: 9in-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/9in-io/openapi/9in-io-users-api-openapi.yml
auth_types: []
description: Every tenant is an OAuth 2.1 / OpenID Connect issuer. The Management API takes a client_credentials bearer token with management:* scopes; tenant OAuth endpoints use authorization code + PKCE (S256) for public clients and client_secret_basic or client_secret_post for confidential clients; devices use the device authorization grant (RFC 8628). Access tokens are JWTs (RFC 9068) or opaque 9in_at_ tokens, verifiable against <issuer>/.well-known/jwks.json.
kind: authentication
layout: security
mechanism_count: 7
method: searched
name: 9in Authentication
name_suffix: Authentication
oauth_flows: []
overview: 9in declares 7 security scheme(s) across its OpenAPI definitions.
provider_name: 9in
provider_slug: 9in-io
scheme_count: 7
schemes:
- applies_to: 9in Management API
  evidence: openapi/9in-io-openapi.yml components.securitySchemes.clientCredentials
  flows:
  - clientCredentials
  name: clientCredentials
  tokenUrl: https://{tenant}.9in.app/oauth/token
  type: oauth2
- applies_to: tenant OAuth/OIDC endpoints
  evidence: https://9in.io/docs/reference/endpoints.md (code_challenge_methods_supported S256)
  flows:
  - authorizationCode
  name: authorizationCodePKCE
  pkce: S256 only
  type: oauth2
- applies_to: tenant OAuth/OIDC endpoints
  evidence: https://9in.io/docs/devices.md
  flows:
  - urn:ietf:params:oauth:grant-type:device_code
  name: deviceAuthorization
  type: oauth2
- evidence: https://9in.io/llms.txt
  name: tenantIssuer
  openIdConnectUrl: https://{tenant}.9in.app/.well-known/openid-configuration
  type: openIdConnect
- evidence: Confidential applications authenticate with HTTP Basic (client_id:client_secret, URL-encoded)
  header: Authorization
  location: header
  name: client_secret_basic
  type: http-basic
- evidence: 'token_endpoint_auth_methods_supported: client_secret_basic, client_secret_post, none (public clients)'
  name: client_secret_post
  type: client_secret_post
- applies_to: 9in MCP Server
  authorization_servers:
  - https://login.9in.io
  evidence: https://app.9in.io/.well-known/oauth-protected-resource (200) and a 401 WWW-Authenticate Bearer challenge on https://app.9in.io/mcp
  flows:
  - authorizationCode
  name: mcpConsole
  scopes:
  - console
  type: oauth2
slug: 9in-io-authentication
source_filename: 9in-io-authentication.yml
source_heading: Authentication Profile
source_url: https://9in.io/docs/reference/endpoints.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://9in.io/docs/reference/endpoints.md\nsources:\n- https://9in.io/docs/reference/endpoints.md\n- https://9in.io/docs/reference/management-api.md\n- https://9in.io/docs/reference/tokens.md\n- openapi/9in-io-openapi.yml\n- https://app.9in.io/.well-known/oauth-protected-resource\nname: 9in authentication\ndescription: Every tenant is an OAuth 2.1 / OpenID Connect issuer. The Management API takes a client_credentials bearer token with management:* scopes; tenant OAuth endpoints use authorization code + PKCE (S256) for public clients and client_secret_basic or client_secret_post for confidential clients; devices use the device authorization grant (RFC 8628). Access tokens are JWTs (RFC 9068) or opaque 9in_at_ tokens, verifiable against <issuer>/.well-known/jwks.json.\ndocs: https://9in.io/docs/reference/endpoints/\nschemes:\n- type: oauth2\n  name: clientCredentials\n  flows:\n  - clientCredentials\n  tokenUrl: https://{tenant}.9in.app/oauth/token\n\
  \  applies_to: 9in Management API\n  evidence: openapi/9in-io-openapi.yml components.securitySchemes.clientCredentials\n- type: oauth2\n  name: authorizationCodePKCE\n  flows:\n  - authorizationCode\n  pkce: S256 only\n  applies_to: tenant OAuth/OIDC endpoints\n  evidence: https://9in.io/docs/reference/endpoints.md (code_challenge_methods_supported S256)\n- type: oauth2\n  name: deviceAuthorization\n  flows:\n  - urn:ietf:params:oauth:grant-type:device_code\n  applies_to: tenant OAuth/OIDC endpoints\n  evidence: https://9in.io/docs/devices.md\n- type: openIdConnect\n  name: tenantIssuer\n  openIdConnectUrl: https://{tenant}.9in.app/.well-known/openid-configuration\n  evidence: https://9in.io/llms.txt\n- type: http-basic\n  name: client_secret_basic\n  location: header\n  header: Authorization\n  evidence: Confidential applications authenticate with HTTP Basic (client_id:client_secret, URL-encoded)\n- type: client_secret_post\n  name: client_secret_post\n  evidence: 'token_endpoint_auth_methods_supported:\
  \ client_secret_basic, client_secret_post, none (public clients)'\n- type: oauth2\n  name: mcpConsole\n  flows:\n  - authorizationCode\n  applies_to: 9in MCP Server\n  authorization_servers:\n  - https://login.9in.io\n  scopes:\n  - console\n  evidence: https://app.9in.io/.well-known/oauth-protected-resource (200) and a 401 WWW-Authenticate Bearer challenge on https://app.9in.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/9in-io/authentication/9in-io-authentication.yml
summary_line: 7 schemes
tags:
- Authentication
- Identity
- OAuth
- OpenID Connect
- SSO
- Passkeys
- MCP
- Developer Tools
- User Management
- Company
---
