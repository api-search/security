---
anonymous_access: false
api_key_in: []
api_specs:
- filename: louez-io-account-api-openapi.yml
  format: yaml
  label: Louez Account API
  slug: louez-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-account-api-openapi.yml
- filename: louez-io-billing-api-openapi.yml
  format: yaml
  label: Louez Billing API
  slug: louez-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-billing-api-openapi.yml
- filename: louez-io-categories-api-openapi.yml
  format: yaml
  label: Louez Categories API
  slug: louez-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-categories-api-openapi.yml
- filename: louez-io-handoffs-api-openapi.yml
  format: yaml
  label: Louez Handoffs API
  slug: louez-io-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-handoffs-api-openapi.yml
- filename: louez-io-inbox-api-openapi.yml
  format: yaml
  label: Louez Inbox API
  slug: louez-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-inbox-api-openapi.yml
- filename: louez-io-jobs-api-openapi.yml
  format: yaml
  label: Louez Jobs API
  slug: louez-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-jobs-api-openapi.yml
- filename: louez-io-online-store-api-openapi.yml
  format: yaml
  label: Louez Online store API
  slug: louez-io-online-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-online-store-api-openapi.yml
- filename: louez-io-partners-api-openapi.yml
  format: yaml
  label: Louez Partners API
  slug: louez-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-partners-api-openapi.yml
- filename: louez-io-payments-api-openapi.yml
  format: yaml
  label: Louez Payments API
  slug: louez-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-payments-api-openapi.yml
- filename: louez-io-products-api-openapi.yml
  format: yaml
  label: Louez Products API
  slug: louez-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-products-api-openapi.yml
- filename: louez-io-reservations-api-openapi.yml
  format: yaml
  label: Louez Reservations API
  slug: louez-io-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-reservations-api-openapi.yml
- filename: louez-io-search-api-openapi.yml
  format: yaml
  label: Louez Search API
  slug: louez-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-search-api-openapi.yml
- filename: louez-io-seasonal-pricing-api-openapi.yml
  format: yaml
  label: Louez Seasonal pricing API
  slug: louez-io-seasonal-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-seasonal-pricing-api-openapi.yml
- filename: louez-io-settings-api-openapi.yml
  format: yaml
  label: Louez Settings API
  slug: louez-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-settings-api-openapi.yml
- filename: louez-io-statistics-api-openapi.yml
  format: yaml
  label: Louez Statistics API
  slug: louez-io-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-statistics-api-openapi.yml
- filename: louez-io-stores-api-openapi.yml
  format: yaml
  label: Louez Stores API
  slug: louez-io-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-stores-api-openapi.yml
- filename: louez-io-stripe-api-openapi.yml
  format: yaml
  label: Louez Stripe API
  slug: louez-io-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-stripe-api-openapi.yml
- filename: louez-io-team-api-openapi.yml
  format: yaml
  label: Louez Team API
  slug: louez-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-team-api-openapi.yml
- filename: louez-io-units-api-openapi.yml
  format: yaml
  label: Louez Units API
  slug: louez-io-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-units-api-openapi.yml
- filename: louez-io-variants-api-openapi.yml
  format: yaml
  label: Louez Variants API
  slug: louez-io-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/louez-io/openapi/louez-io-variants-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Louez Authentication
name_suffix: Authentication
oauth_flows: []
overview: Louez secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Louez
provider_slug: louez-io
scheme_count: 2
schemes:
- bearerFormat: lz_…
  description: 'A Louez API key, sent as `Authorization: Bearer lz_…`. A key works on its store only.'
  errors:
  - UNAUTHENTICATED
  - CREDENTIAL_NOT_ACCEPTED
  - PERMISSION_DENIED
  - NO_STORE_ACCESS
  - API_ACCESS_NOT_IN_PLAN
  issued: Louez dashboard, Settings > Integrations > MCP, API keys section (/dashboard/settings/integrations/mcp)
  key_prefix: lz_
  name: apiKey
  scheme: bearer
  scope: store-bound; per-key read/change rights; an option to require confirmations
  shown_once: true
  sources:
  - openapi/louez-io-openapi.yml
  type: http
- applies_to: MCP server https://app.louez.io/api/mcp only
  description: OAuth sign-in with the Louez account; Louez is the authorization server; clients identify with a Client ID Metadata Document or dynamic client registration. The REST API refuses OAuth access tokens with CREDENTIAL_NOT_ACCEPTED.
  name: mcp-oauth
  sources:
  - https://louez.io/llms-full.txt
  type: oauth2
slug: louez-io-authentication
source_filename: louez-io-authentication.yml
source_heading: Authentication Profile
source_url: https://app.louez.io/api/v1/openapi.json
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.louez.io/api/v1/openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: lz_…\n  description: 'A Louez API key, sent as `Authorization: Bearer lz_…`. A key works on its store only.'\n  sources:\n  - openapi/louez-io-openapi.yml\n  key_prefix: lz_\n  issued: Louez dashboard, Settings > Integrations > MCP, API keys section (/dashboard/settings/integrations/mcp)\n  shown_once: true\n  scope: store-bound; per-key read/change rights; an option to require confirmations\n  errors:\n  - UNAUTHENTICATED\n  - CREDENTIAL_NOT_ACCEPTED\n  - PERMISSION_DENIED\n  - NO_STORE_ACCESS\n  - API_ACCESS_NOT_IN_PLAN\n- name: mcp-oauth\n  type: oauth2\n  applies_to: MCP server https://app.louez.io/api/mcp only\n  description: OAuth sign-in with the Louez account; Louez is the authorization server; clients identify with a Client ID Metadata Document or dynamic client registration.\
  \ The REST API refuses OAuth access\n    tokens with CREDENTIAL_NOT_ACCEPTED.\n  sources:\n  - https://louez.io/llms-full.txt\ndocs: https://app.louez.io/api/v1/docs\nsources:\n- https://app.louez.io/api/v1/openapi.json\n- https://louez.io/llms-full.txt\n"
source_yaml_url: https://artifacts.apis.io/louez-io/authentication/louez-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Equipment Rental
- Rental Management
- Software-as-a-Service
- Booking
- Payments
- E-Signature
- Open Source
- MCP
---
