---
anonymous_access: false
api_key_in: []
api_specs:
- filename: finatic-dev-account-grants-api-openapi.yml
  format: yaml
  label: Finatic Account Grants API
  slug: finatic-dev-account-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-account-grants-api-openapi.yml
- filename: finatic-dev-accounts-api-openapi.yml
  format: yaml
  label: Finatic Accounts API
  slug: finatic-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-accounts-api-openapi.yml
- filename: finatic-dev-integrations-api-openapi.yml
  format: yaml
  label: Finatic Integrations API
  slug: finatic-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-integrations-api-openapi.yml
- filename: finatic-dev-market-data-api-openapi.yml
  format: yaml
  label: Finatic Market Data API
  slug: finatic-dev-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-market-data-api-openapi.yml
- filename: finatic-dev-portal-api-openapi.yml
  format: yaml
  label: Finatic Portal API
  slug: finatic-dev-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-portal-api-openapi.yml
- filename: finatic-dev-realtime-api-openapi.yml
  format: yaml
  label: Finatic Realtime API
  slug: finatic-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-realtime-api-openapi.yml
- filename: finatic-dev-session-api-openapi.yml
  format: yaml
  label: Finatic Session API
  slug: finatic-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-session-api-openapi.yml
- filename: finatic-dev-sessions-api-openapi.yml
  format: yaml
  label: Finatic Sessions API
  slug: finatic-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-sessions-api-openapi.yml
- filename: finatic-dev-user-lifecycle-api-openapi.yml
  format: yaml
  label: Finatic User Lifecycle API
  slug: finatic-dev-user-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-user-lifecycle-api-openapi.yml
- filename: finatic-dev-webhooks-api-openapi.yml
  format: yaml
  label: Finatic Webhooks API
  slug: finatic-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-webhooks-api-openapi.yml
auth_types: []
description: Finatic supports multiple authentication schemes including API keys, sessions, realtime tickets, and OAuth 2.1 tokens.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Finatic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Finatic declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Finatic
provider_slug: finatic-dev
scheme_count: 4
schemes:
- evidence: Company API key fntc_live_... / fntc_sandbox_... x-api-key header, server only
  header: x-api-key
  how_to_obtain: Create a company API key in the Finatic dashboard under Settings → API keys.
  location: header
  name: Company API key
  type: apiKey
- evidence: Personal API key fntc_live_... / fntc_sandbox_... (created under Settings, API keys on a personal account) x-api-key header, server only
  header: x-api-key
  how_to_obtain: Create a personal API key in the Finatic dashboard under Settings → API keys on a personal account.
  location: header
  name: Personal API key
  type: apiKey
- evidence: 'Session sessionId from a session route or the Client SDK x-session-id header, or Authorization: Bearer <sessionId>'
  header: Authorization
  how_to_obtain: Create a session via POST /api/v1/sessions using an API key; the response includes a session_id.
  location: header
  name: Session token
  type: http-bearer
- evidence: 'Authorization: Bearer <ticket> header, or a first auth message (the ?ticket= query is deprecated)'
  header: Authorization
  how_to_obtain: Request a realtime ticket via POST /api/v1/realtime/ticket using a valid session.
  location: header
  name: Realtime ticket
  type: http-bearer
slug: finatic-dev-authentication
source_filename: finatic-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://finatic.dev/docs/quick-start/authentication
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://finatic.dev/docs/quick-start/authentication\nsources:\n- https://finatic.dev/docs/quick-start/authentication\n- https://finatic.dev/docs/quick-start/installation\n- https://finatic.dev/docs/quick-start/quick-start\n- https://finatic.dev/docs/quick-start/connecting-brokers\ndescription: Finatic supports multiple authentication schemes including API keys, sessions, realtime tickets, and OAuth 2.1 tokens.\nschemes:\n- type: apiKey\n  name: Company API key\n  evidence: Company API key fntc_live_... / fntc_sandbox_... x-api-key header, server only\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a company API key in the Finatic dashboard under Settings → API keys.\n- type: apiKey\n  name: Personal API key\n  evidence: Personal API key fntc_live_... / fntc_sandbox_... (created under Settings, API keys on a personal account) x-api-key header, server\n    only\n\
  \  location: header\n  header: x-api-key\n  how_to_obtain: Create a personal API key in the Finatic dashboard under Settings → API keys on a personal account.\n- type: http-bearer\n  name: Session token\n  evidence: 'Session sessionId from a session route or the Client SDK x-session-id header, or Authorization: Bearer <sessionId>'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a session via POST /api/v1/sessions using an API key; the response includes a session_id.\n- type: http-bearer\n  name: Realtime ticket\n  evidence: 'Authorization: Bearer <ticket> header, or a first auth message (the ?ticket= query is deprecated)'\n  location: header\n  header: Authorization\n  how_to_obtain: Request a realtime ticket via POST /api/v1/realtime/ticket using a valid session.\nnote: OAuth flow URLs and scopes are not provided on the referenced pages; therefore they are omitted. 1 extracted row(s) were dropped because\n  their quote was not on the page.\ndocs: https://finatic.dev/docs/quick-start/authentication\n"
source_yaml_url: https://artifacts.apis.io/finatic-dev/authentication/finatic-dev-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Brokerage
- Fintech
- Trading
---
