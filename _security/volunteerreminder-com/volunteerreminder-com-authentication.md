---
anonymous_access: false
api_key_in: []
api_specs:
- filename: volunteerreminder-com-account-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Account API
  slug: volunteerreminder-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-account-api-openapi.yml
- filename: volunteerreminder-com-billing-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Billing API
  slug: volunteerreminder-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-billing-api-openapi.yml
- filename: volunteerreminder-com-contacts-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Contacts API
  slug: volunteerreminder-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-contacts-api-openapi.yml
- filename: volunteerreminder-com-imports-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Imports API
  slug: volunteerreminder-com-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-imports-api-openapi.yml
- filename: volunteerreminder-com-keys-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Keys API
  slug: volunteerreminder-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-keys-api-openapi.yml
- filename: volunteerreminder-com-pricing-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Pricing API
  slug: volunteerreminder-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-pricing-api-openapi.yml
- filename: volunteerreminder-com-reminders-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Reminders API
  slug: volunteerreminder-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-reminders-api-openapi.yml
- filename: volunteerreminder-com-schedules-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Schedules API
  slug: volunteerreminder-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-schedules-api-openapi.yml
- filename: volunteerreminder-com-signups-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Signups API
  slug: volunteerreminder-com-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-signups-api-openapi.yml
auth_types: []
description: Authentication methods for VolunteerReminder
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tall Timbers Group LLC Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tall Timbers Group LLC declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tall Timbers Group LLC
provider_slug: volunteerreminder-com
scheme_count: 2
schemes:
- authorize_url: https://volunteerreminder.com/oauth/authorize
  evidence: Use this when the client speaks OAuth 2.1 authorization code + PKCE.
  flows:
  - authorization_code
  how_to_obtain: Register the client at https://volunteerreminder.com/oauth/register (RFC 7591 public client) and then have the coordinator sign in at the authorize endpoint to receive an authorization code, which is exchanged at the token endpoint for a short‑lived `vra_` access token.
  name: OAuth Allow (authorization code + PKCE)
  scopes:
  - read
  - schedules:write
  - contacts:write
  - reminders:write
  type: oauth2
- evidence: 'Send `Authorization: Bearer vrk_…` on MCP and REST v1 calls.'
  header: Authorization
  how_to_obtain: After signing in, mint a key at https://volunteerreminder.com/account/security and use the resulting `vrk_` token as a Bearer token.
  location: header
  name: API‑key bearer
  type: http-bearer
slug: volunteerreminder-com-authentication
source_filename: volunteerreminder-com-authentication.yml
source_heading: Authentication Profile
source_url: https://volunteerreminder.com/auth.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://volunteerreminder.com/auth.md\nsources:\n- https://volunteerreminder.com/auth.md\n- https://volunteerreminder.com/alternatives/volunteerhub\ndescription: Authentication methods for VolunteerReminder\nschemes:\n- type: oauth2\n  name: OAuth Allow (authorization code + PKCE)\n  evidence: Use this when the client speaks OAuth 2.1 authorization code + PKCE.\n  flows:\n  - authorization_code\n  authorize_url: https://volunteerreminder.com/oauth/authorize\n  scopes:\n  - read\n  - schedules:write\n  - contacts:write\n  - reminders:write\n  how_to_obtain: Register the client at https://volunteerreminder.com/oauth/register (RFC 7591 public client) and then have the coordinator sign\n    in at the authorize endpoint to receive an authorization code, which is exchanged at the token endpoint for a short‑lived `vra_` access token.\n- type: http-bearer\n  name: API‑key bearer\n  evidence:\
  \ 'Send `Authorization: Bearer vrk_…` on MCP and REST v1 calls.'\n  location: header\n  header: Authorization\n  how_to_obtain: After signing in, mint a key at https://volunteerreminder.com/account/security and use the resulting `vrk_` token as a Bearer\n    token.\ndocs: https://volunteerreminder.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/volunteerreminder-com/authentication/volunteerreminder-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
---
