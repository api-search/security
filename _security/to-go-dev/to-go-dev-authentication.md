---
anonymous_access: false
api_key_in: []
api_specs:
- filename: to-go-dev-openapi-generated.yml
  format: yaml
  label: ToGO API
  slug: to-go-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/to-go-dev/openapi/_ae-authored/to-go-dev-openapi-generated.yml
auth_types: []
description: Authentication schemes documented for ToGO framework and its plugins.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ToGO Authentication
name_suffix: Authentication
oauth_flows: []
overview: ToGO declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ToGO
provider_slug: to-go-dev
scheme_count: 3
schemes:
- evidence: Login/JWT — HS256, expiry-required, issuer-pinned; bcrypt passwords.
  header: Authorization
  location: header
  name: JWT login
  type: http-bearer
- evidence: 'In production the acting user comes from the authenticated API key ( Authorization: Bearer <key> ) via Service.Middleware ;'
  header: Authorization
  how_to_obtain: Generate a key via POST /api/billing/keys
  location: header
  name: Billing API key
  type: apiKey
- authorize_url: GET /oauth/authorize
  evidence: OAuth2 / OIDC authorization server for togo — be an identity provider, not just a consumer.
  flows:
  - authorization_code
  - client_credentials
  - refresh_token
  how_to_obtain: Register a client via POST /api/oauth/clients and follow the OAuth2 flow.
  name: OAuth2 server
  type: oauth2
slug: to-go-dev-authentication
source_filename: to-go-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://to-go.dev/en/docs/guide/auth
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://to-go.dev/en/docs/guide/auth\nsources:\n- https://to-go.dev/en/docs/guide/auth\n- https://to-go.dev/en/plugins/billing\n- https://to-go.dev/en/plugins/oauth-server\n- https://to-go.dev/en/plugins/auth\ndescription: Authentication schemes documented for ToGO framework and its plugins.\nschemes:\n- type: http-bearer\n  name: JWT login\n  evidence: Login/JWT — HS256, expiry-required, issuer-pinned; bcrypt passwords.\n  location: header\n  header: Authorization\n- type: apiKey\n  name: Billing API key\n  evidence: 'In production the acting user comes from the authenticated API key ( Authorization: Bearer <key> ) via Service.Middleware ;'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a key via POST /api/billing/keys\n- type: oauth2\n  name: OAuth2 server\n  evidence: OAuth2 / OIDC authorization server for togo — be an identity provider, not just a consumer.\n\
  \  flows:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  authorize_url: GET /oauth/authorize\n  how_to_obtain: Register a client via POST /api/oauth/clients and follow the OAuth2 flow.\ndocs: https://to-go.dev/en/docs/guide/auth\n"
source_yaml_url: https://artifacts.apis.io/to-go-dev/authentication/to-go-dev-authentication.yml
summary_line: 3 schemes
tags:
- Go
- Framework
- Open Source
- Web Development
---
