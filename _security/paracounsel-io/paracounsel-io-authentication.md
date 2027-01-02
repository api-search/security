---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Paracounsel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paracounsel declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Paracounsel
provider_slug: paracounsel-io
scheme_count: 2
schemes:
- flows:
    authorizationCode:
      authorizationUrl: https://api.paracounsel.io/authorize
      pkce: S256 (required)
      scopes: {}
      tokenUrl: https://api.paracounsel.io/token
  name: oauth2
  note: OpenID Connect not supported; /.well-known/openid-configuration returns 404 by design (per the PDF).
  oidc: false
  refresh_tokens: false
  registration_endpoint: https://api.paracounsel.io/register
  token_endpoint_auth_methods:
  - none
  token_lifetime: 'No fixed expiry. A deliberate design choice: tokens remain valid until explicitly revoked, rather than expiring on a timer with a refresh grant.'
  type: oauth2
- header: Authorization
  key_prefix: pc_
  name: apiKey
  note: 'Developer setup page: "Authorization header: Bearer pc_... (using the real key)"; keys are issued per user from the account and can be rotated.'
  scheme: bearer
  type: http
slug: paracounsel-io-authentication
source_filename: paracounsel-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://paracounsel.io/docs/paracounsel-mcp-spec.pdf\n- https://paracounsel.io/setup/developers\n- https://api.paracounsel.io/.well-known/oauth-authorization-server\ndocs: https://paracounsel.io/docs/paracounsel-mcp-spec.pdf\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.paracounsel.io/authorize\n      tokenUrl: https://api.paracounsel.io/token\n      pkce: S256 (required)\n      scopes: {}\n  registration_endpoint: https://api.paracounsel.io/register\n  token_endpoint_auth_methods:\n  - none\n  refresh_tokens: false\n  token_lifetime: 'No fixed expiry. A deliberate design choice: tokens remain valid until explicitly revoked, rather\n    than expiring on a timer with a refresh grant.'\n  oidc: false\n  note: OpenID Connect not supported; /.well-known/openid-configuration returns 404 by design (per the PDF).\n- name: apiKey\n  type: http\n  scheme: bearer\n\
  \  header: Authorization\n  key_prefix: pc_\n  note: 'Developer setup page: \"Authorization header: Bearer pc_... (using the real key)\"; keys are issued per user\n    from the account and can be rotated.'\nsummary: The MCP server at api.paracounsel.io/mcp/ accepts OAuth 2.1 authorization-code tokens with mandatory PKCE\n  (public clients, dynamic client registration) or a per-user Bearer API key prefixed pc_.\n"
source_yaml_url: https://artifacts.apis.io/paracounsel-io/authentication/paracounsel-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Legal
- Legal Tech
- Artificial Intelligence
- MCP
- Contract Review
- AI Governance
- Law Firms
---
