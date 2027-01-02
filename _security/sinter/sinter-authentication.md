---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sinter-customer-api-openapi.yml
  format: yaml
  label: Sinter Customer API
  slug: sinter-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinter/openapi/sinter-customer-api-openapi.yml
auth_types: []
description: Authentication methods for Sinter API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sinter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sinter declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sinter
provider_slug: sinter
scheme_count: 3
schemes:
- evidence: 'Authorization: Bearer sk_sinter_...'
  header: Authorization
  how_to_obtain: Created on the Dashboard page after signing in, or by a device login.
  location: header
  name: API Key
  scopes:
  - quotes
  - orders
  - purchase
  type: http-bearer
- authorize_url: https://sinter.systems/v1/device/start
  evidence: Device login 1. Start curl -sS -X POST https://sinter.systems/v1/device/start ...
  how_to_obtain: POST to /v1/device/start to get a device_code, then poll /v1/device/token until an api_key is returned.
  name: Device Login
  note: 'A Sinter-specific device login that issues an API key (not an OAuth access token); polling errors mirror RFC 8628: authorization_pending, slow_down, access_denied, expired_token, invalid_grant. Codes expire after 10 minutes.'
  scopes:
  - quotes
  - orders
  - purchase
  token_url: https://sinter.systems/v1/device/token
  type: oauth2
- access_token_lifetime: 1 hour
  audience_note: Accepted only by /mcp, never by /v1.
  authorize_url: https://quote.sinter.systems/oauth/authorize
  evidence: The MCP server at https://quote.sinter.systems/mcp uses OAuth 2.1.
  flow: authorization_code
  how_to_obtain: Clients discover, register and open the approval page; the user signs in to Sinter and approves.
  metadata: https://quote.sinter.systems/.well-known/oauth-authorization-server
  name: MCP OAuth
  pkce: S256
  refresh_token: 30 days. Rotates on every use; a reused one ends the connection.
  registration_url: https://quote.sinter.systems/oauth/register
  revocation_url: https://quote.sinter.systems/oauth/revoke
  scopes:
  - quotes
  - orders
  - purchase
  token_url: https://quote.sinter.systems/oauth/token
  type: oauth2
slug: sinter-authentication
source_filename: sinter-authentication.yml
source_heading: Authentication Profile
source_url: https://www.sinter.systems/docs/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.sinter.systems/docs/authentication\nsources:\n- https://www.sinter.systems/docs/authentication\n- https://www.sinter.systems/docs/authentication\n- https://www.sinter.systems/docs/quickstart\n- https://www.sinter.systems/docs/quickstart\ndescription: Authentication methods for Sinter API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Authorization: Bearer sk_sinter_...'\n  location: header\n  header: Authorization\n  scopes:\n  - quotes\n  - orders\n  - purchase\n  how_to_obtain: Created on the Dashboard page after signing in, or by a device login.\n- type: oauth2\n  name: Device Login\n  evidence: Device login 1. Start curl -sS -X POST https://sinter.systems/v1/device/start ...\n  token_url: https://sinter.systems/v1/device/token\n  authorize_url: https://sinter.systems/v1/device/start\n  scopes:\n  - quotes\n  - orders\n  - purchase\n  how_to_obtain:\
  \ POST to /v1/device/start to get a device_code, then poll /v1/device/token until an api_key is returned.\n  note: 'A Sinter-specific device login that issues an API key (not an OAuth access token); polling errors mirror RFC 8628: authorization_pending, slow_down, access_denied, expired_token, invalid_grant.\n    Codes expire after 10 minutes.'\n- type: oauth2\n  name: MCP OAuth\n  evidence: The MCP server at https://quote.sinter.systems/mcp uses OAuth 2.1.\n  scopes:\n  - quotes\n  - orders\n  - purchase\n  how_to_obtain: Clients discover, register and open the approval page; the user signs in to Sinter and approves.\n  flow: authorization_code\n  pkce: S256\n  authorize_url: https://quote.sinter.systems/oauth/authorize\n  token_url: https://quote.sinter.systems/oauth/token\n  registration_url: https://quote.sinter.systems/oauth/register\n  revocation_url: https://quote.sinter.systems/oauth/revoke\n  metadata: https://quote.sinter.systems/.well-known/oauth-authorization-server\n  access_token_lifetime:\
  \ 1 hour\n  refresh_token: 30 days. Rotates on every use; a reused one ends the connection.\n  audience_note: Accepted only by /mcp, never by /v1.\ndocs: https://www.sinter.systems/docs/authentication\nspec_gap: The published OpenAPI declares no securitySchemes; the overlay overlays/sinter-openapi-overlay.yaml adds the documented bearer scheme.\n"
source_yaml_url: https://artifacts.apis.io/sinter/authentication/sinter-authentication.yml
summary_line: 3 schemes
tags:
- Company
- 3D Printing
- Manufacturing
- Quoting
- Order
- MCP
- AI Agents
---
