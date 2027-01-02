---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lenseo-io-account-api-openapi.yml
  format: yaml
  label: LenSEO Account API
  slug: lenseo-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-account-api-openapi.yml
- filename: lenseo-io-locations-api-openapi.yml
  format: yaml
  label: LenSEO Locations API
  slug: lenseo-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-locations-api-openapi.yml
- filename: lenseo-io-plan-api-openapi.yml
  format: yaml
  label: LenSEO Plan API
  slug: lenseo-io-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-plan-api-openapi.yml
- filename: lenseo-io-reports-api-openapi.yml
  format: yaml
  label: LenSEO Reports API
  slug: lenseo-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-reports-api-openapi.yml
- filename: lenseo-io-scans-api-openapi.yml
  format: yaml
  label: LenSEO Scans API
  slug: lenseo-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-scans-api-openapi.yml
- filename: lenseo-io-webhooks-api-openapi.yml
  format: yaml
  label: LenSEO Webhooks API
  slug: lenseo-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenseo-io/openapi/lenseo-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LenSEO Authentication
name_suffix: Authentication
oauth_flows: []
overview: LenSEO secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: LenSEO
provider_slug: lenseo-io
scheme_count: 2
schemes:
- description: An API key, lsk_…
  format: 'Authorization: Bearer lsk_…'
  header: Authorization
  in: header
  key_prefix: lsk_
  management: Keys are made and revoked in Settings › API keys; only Admins can. A key is shown once and LenSEO keeps only its SHA-256 fingerprint.
  name: apiKey
  permissions: 'A key works on the account that made it, with a Member''s rights: it reads and starts work, but can''t change billing, the team or keys.'
  revocation: Revoking a key stops it at once and removes the webhooks it subscribed.
  scheme: bearer
  sources:
  - openapi/lenseo-io-openapi.yml
  type: http
- authorization_servers:
  - https://clerk.lenseo.io
  description: The MCP connector signs users in with their LenSEO account in the assistant's sign-in window; a client without that sign-in can send an API key in the Authorization header instead.
  name: mcp-oauth
  scopes_supported:
  - profile
  - email
  sources:
  - https://lenseo.io/.well-known/oauth-protected-resource
  - https://lenseo.io/docs/ai-assistants
  surface: https://lenseo.io/mcp
  type: oauth2
slug: lenseo-io-authentication
source_filename: lenseo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://lenseo.io/docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An API key, lsk_…\n  sources:\n  - openapi/lenseo-io-openapi.yml\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer lsk_…'\n  key_prefix: lsk_\n  management: Keys are made and revoked in Settings › API keys; only Admins can. A key is shown once and LenSEO keeps only its SHA-256 fingerprint.\n  permissions: 'A key works on the account that made it, with a Member''s rights: it reads and starts work, but can''t change billing, the team or keys.'\n  revocation: Revoking a key stops it at once and removes the webhooks it subscribed.\n- name: mcp-oauth\n  type: oauth2\n  surface: https://lenseo.io/mcp\n  authorization_servers:\n  - https://clerk.lenseo.io\n  scopes_supported:\n  - profile\n  - email\n  description: The MCP connector signs users in with their LenSEO account\
  \ in the assistant's sign-in window; a client without that sign-in can send an API key in the Authorization header instead.\n  sources:\n  - https://lenseo.io/.well-known/oauth-protected-resource\n  - https://lenseo.io/docs/ai-assistants\ndocs: https://lenseo.io/docs/authentication\nunauthenticated_routes:\n- route: GET /api/public/v1/files/reports/{token}\n  note: 'The only route without a key is a report''s PDF: its signed link is enough, for 7 days.'\nerrors:\n- status: 401\n  code: unauthenticated\n- status: 401\n  code: invalid_key\n- status: 402\n  code: entitlement_exceeded\n"
source_yaml_url: https://artifacts.apis.io/lenseo-io/authentication/lenseo-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Local SEO
- Google Maps
- Rank Tracking
- SEO
- AI Visibility
- Marketing
- MCP
---
