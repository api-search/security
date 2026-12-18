---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ekho-action-items-api-openapi.yml
  format: yaml
  label: Ekho Action items API
  slug: ekho-action-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-action-items-api-openapi.yml
- filename: ekho-catalog-api-openapi.yml
  format: yaml
  label: Ekho Catalog API
  slug: ekho-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-catalog-api-openapi.yml
- filename: ekho-checkout-carts-api-openapi.yml
  format: yaml
  label: Ekho Checkout Carts API
  slug: ekho-checkout-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-checkout-carts-api-openapi.yml
- filename: ekho-events-api-openapi.yml
  format: yaml
  label: Ekho Events API
  slug: ekho-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-events-api-openapi.yml
- filename: ekho-identity-api-openapi.yml
  format: yaml
  label: Ekho Identity API
  slug: ekho-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-identity-api-openapi.yml
- filename: ekho-inventory-api-openapi.yml
  format: yaml
  label: Ekho Inventory API
  slug: ekho-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-inventory-api-openapi.yml
- filename: ekho-leads-api-openapi.yml
  format: yaml
  label: Ekho Leads API
  slug: ekho-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-leads-api-openapi.yml
- filename: ekho-locations-api-openapi.yml
  format: yaml
  label: Ekho Locations API
  slug: ekho-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-locations-api-openapi.yml
- filename: ekho-orders-api-openapi.yml
  format: yaml
  label: Ekho Orders API
  slug: ekho-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-orders-api-openapi.yml
- filename: ekho-preorders-api-openapi.yml
  format: yaml
  label: Ekho Preorders API
  slug: ekho-preorders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho/openapi/ekho-preorders-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ekho Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ekho secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ekho
provider_slug: ekho
scheme_count: 1
schemes:
- description: Scoped API token shaped `ekho_{env}_{hex}`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ekho-openapi.yml
  token_format: ekho_{env}_{hex}
  type: http
slug: ekho-authentication
source_filename: ekho-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource:\n- https://api.ekho.com/openapi.json\n- https://docs.ekho.com/transaction-engine/settings/team\n- https://www.ekho.com/blog?filter=changelog\ndocs: https://docs.ekho.com/transaction-engine/settings/team\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Scoped API token shaped `ekho_{env}_{hex}`.\n  token_format: ekho_{env}_{hex}\n  sources:\n  - openapi/ekho-openapi.yml\ntoken_scopes:\n  note: Per-token scopes named in the provider-hosted OpenAPI operation descriptions (bearer API token scopes, not OAuth 2.0). GET /me returns \"the token id, display prefix, accounts, and scopes of the caller.\"\n  scopes:\n  - carts:write\n  - inventory:read\n  - leads:read\n  - locations:read\n  - locations:write\n  - manufacturers:read\n  - orders:read\n  - orders:write\n  - payments:read\n  - payouts:read\n  - preorders:read\n  - preorders:write\n  - webhooks:read\n  - webhooks:write\n\
  token_management:\n  where: Admin Portal Developers section (API tokens, webhooks, events and logs)\n  who: Admin and Developer roles; hidden from Members\n  evidence: \"Developer: everything a Member can do and see, plus the Developers section (API tokens, webhook event destinations, events and logs).\"\n  source: https://docs.ekho.com/transaction-engine/settings/team\napi_reference_access:\n  note: The API reference on docs.ekhodealer.com (the problem-type URIs in the contract point there) redirects to https://portal.ekho.com/auth/mintlify, i.e. it is gated behind an Ekho portal login. Probed 2026-12-15 with GET only.\n"
source_yaml_url: https://artifacts.apis.io/ekho/authentication/ekho-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Automotive
- Vehicle Commerce
- Dealerships
- Powersports
- AI Sales Agents
- Checkout
- Financing
- Titling and Registration
- E-Commerce
---
