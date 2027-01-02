---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orbitkit-io-openapi-generated.yml
  format: yaml
  label: OrbitKit API
  slug: orbitkit-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbitkit-io/openapi/_ae-authored/orbitkit-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OrbitKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: OrbitKit declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: OrbitKit
provider_slug: orbitkit-io
scheme_count: 2
schemes:
- format: 'Authorization: Bearer <api-key>'
  header: Authorization
  in: header
  key_prefix: ok_
  lifetime: API keys never expire; valid until revoked
  limits: Maximum 10 active API keys per account; creating a key requires a card saved as the payment method (402 NO_PAYMENT_METHOD otherwise)
  name: bearer
  restrictions: 'Eight requests refuse a key with 403 FORBIDDEN and need a signed-in session on the Account page: creating and revoking keys, saving a card and making it the default, starting a subscription in the web payment form, the billing portal, disconnecting Stripe and deleting the account.'
  scheme: bearer
  surfaces:
  - rest
  - cli
  - mcp
  - github-action
  type: http
- authorization_endpoint: https://api.orbitkit.io/oauth/authorize
  flows:
  - authorizationCode
  issuer: https://api.orbitkit.io
  name: mcp-oauth
  note: OAuth 2.1 with PKCE for AI apps signing in to the MCP server; access tokens last an hour; connections end after 90 days unused or on disconnect. Endpoints read from published metadata, not called.
  pkce: S256
  registration_endpoint: https://api.orbitkit.io/oauth/register
  scopes:
  - orbitkit
  - offline_access
  - openid
  surfaces:
  - mcp
  token_endpoint: https://api.orbitkit.io/oauth/token
  type: oauth2
slug: orbitkit-io-authentication
source_filename: orbitkit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://orbitkit.io/api/authentication/\n- https://orbitkit.io/api/api-keys/\n- https://orbitkit.io/api/mcp-server/\n- https://api.orbitkit.io/.well-known/oauth-authorization-server\ndocs: https://orbitkit.io/api/authentication/\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <api-key>'\n  key_prefix: ok_\n  surfaces:\n  - rest\n  - cli\n  - mcp\n  - github-action\n  lifetime: API keys never expire; valid until revoked\n  limits: Maximum 10 active API keys per account; creating a key requires a card saved as the payment method (402 NO_PAYMENT_METHOD otherwise)\n  restrictions: 'Eight requests refuse a key with 403 FORBIDDEN and need a signed-in session on the Account page: creating and revoking keys, saving a card and making it the default, starting a subscription in the web payment form, the billing portal, disconnecting Stripe and deleting\
  \ the account.'\n- name: mcp-oauth\n  type: oauth2\n  flows:\n  - authorizationCode\n  pkce: S256\n  issuer: https://api.orbitkit.io\n  authorization_endpoint: https://api.orbitkit.io/oauth/authorize\n  token_endpoint: https://api.orbitkit.io/oauth/token\n  registration_endpoint: https://api.orbitkit.io/oauth/register\n  scopes:\n  - orbitkit\n  - offline_access\n  - openid\n  surfaces:\n  - mcp\n  note: OAuth 2.1 with PKCE for AI apps signing in to the MCP server; access tokens last an hour; connections end after 90 days unused or on disconnect. Endpoints read from published metadata, not called.\nunauthenticated_operations:\n- GET /api/health\n- GET /api/client-region\nerrors:\n  '401': UNAUTHORIZED — \"Invalid or expired token\" or \"Missing or invalid authorization header\"\n"
source_yaml_url: https://artifacts.apis.io/orbitkit-io/authentication/orbitkit-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Mobile App
- App Store
- Google Play
- Privacy
- Compliance
- Hosting
- MCP
- Developer Tools
---
