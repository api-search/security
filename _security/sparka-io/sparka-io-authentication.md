---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sparka-io-openapi-generated.yml
  format: yaml
  label: Sparka API
  slug: sparka-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparka-io/openapi/_ae-authored/sparka-io-openapi-generated.yml
auth_types: []
description: Authentication schemes for Sparka API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sparka Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sparka declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sparka
provider_slug: sparka-io
scheme_count: 3
schemes:
- evidence: 'A secret key ( spk_live_… ) acts for your whole account. Send it in the Authorization header: curl https://sparka.io/v1/account -H "Authorization: Bearer spk_live_..."'
  header: Authorization
  how_to_obtain: Create and revoke keys on your account page.
  location: header
  name: Secret key
  type: http-bearer
- evidence: 'On the MCP endpoint a key may also be sent as X-API-Key: spk_live_… .'
  header: X-API-Key
  how_to_obtain: Create and revoke keys on your account page.
  location: header
  name: Secret key (alternative header)
  type: apiKey
- evidence: MCP sign-in (OAuth) Assistants that support MCP sign-in open a Sparka window, you sign in with Google, Amazon or your email and approve the app, and the assistant gets its own token.
  how_to_obtain: Use the OAuth authorization server at https://sparka.io/.well-known/oauth-authorization-server with PKCE (S256) and public client registration.
  name: MCP sign‑in
  scopes:
  - sparka
  type: oauth2
slug: sparka-io-authentication
source_filename: sparka-io-authentication.yml
source_heading: Authentication Profile
source_url: https://sparka.io/docs/auth
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sparka.io/docs/auth\nsources:\n- https://sparka.io/docs/auth\n- https://sparka.io/docs/quickstart\ndescription: Authentication schemes for Sparka API\nschemes:\n- type: http-bearer\n  name: Secret key\n  evidence: 'A secret key ( spk_live_… ) acts for your whole account. Send it in the Authorization header: curl https://sparka.io/v1/account -H\n    \"Authorization: Bearer spk_live_...\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke keys on your account page.\n- type: apiKey\n  name: Secret key (alternative header)\n  evidence: 'On the MCP endpoint a key may also be sent as X-API-Key: spk_live_… .'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create and revoke keys on your account page.\n- type: oauth2\n  name: MCP sign‑in\n  evidence: MCP sign-in (OAuth) Assistants that support MCP sign-in open a Sparka window, you sign in\
  \ with Google, Amazon or your email and approve\n    the app, and the assistant gets its own token.\n  scopes:\n  - sparka\n  how_to_obtain: Use the OAuth authorization server at https://sparka.io/.well-known/oauth-authorization-server with PKCE (S256) and public client\n    registration.\ndocs: https://sparka.io/docs/auth\n"
source_yaml_url: https://artifacts.apis.io/sparka-io/authentication/sparka-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Live Polling
- AI Integration
- Interactive Presentations
- Developer API
---
