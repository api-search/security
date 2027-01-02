---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: atlas-kitchen-addresses-api-openapi.yml
  format: yaml
  label: Atlas Addresses API
  slug: atlas-kitchen-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-addresses-api-openapi.yml
- filename: atlas-kitchen-brands-api-openapi.yml
  format: yaml
  label: Atlas Brands API
  slug: atlas-kitchen-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-brands-api-openapi.yml
- filename: atlas-kitchen-cart-api-openapi.yml
  format: yaml
  label: Atlas Cart API
  slug: atlas-kitchen-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-cart-api-openapi.yml
- filename: atlas-kitchen-carts-api-openapi.yml
  format: yaml
  label: Atlas Carts API
  slug: atlas-kitchen-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-carts-api-openapi.yml
- filename: atlas-kitchen-cash-vouchers-api-openapi.yml
  format: yaml
  label: Atlas Cash Vouchers API
  slug: atlas-kitchen-cash-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-cash-vouchers-api-openapi.yml
- filename: atlas-kitchen-channel-api-openapi.yml
  format: yaml
  label: Atlas Channel API
  slug: atlas-kitchen-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-channel-api-openapi.yml
- filename: atlas-kitchen-loyalty-api-openapi.yml
  format: yaml
  label: Atlas Loyalty API
  slug: atlas-kitchen-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-loyalty-api-openapi.yml
- filename: atlas-kitchen-menu-api-openapi.yml
  format: yaml
  label: Atlas Menu API
  slug: atlas-kitchen-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-menu-api-openapi.yml
- filename: atlas-kitchen-menus-api-openapi.yml
  format: yaml
  label: Atlas Menus API
  slug: atlas-kitchen-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-menus-api-openapi.yml
- filename: atlas-kitchen-order-api-openapi.yml
  format: yaml
  label: Atlas Order API
  slug: atlas-kitchen-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-order-api-openapi.yml
- filename: atlas-kitchen-outlets-api-openapi.yml
  format: yaml
  label: Atlas Outlets API
  slug: atlas-kitchen-outlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-outlets-api-openapi.yml
- filename: atlas-kitchen-payment-api-openapi.yml
  format: yaml
  label: Atlas Payment API
  slug: atlas-kitchen-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-payment-api-openapi.yml
- filename: atlas-kitchen-profile-api-openapi.yml
  format: yaml
  label: Atlas Profile API
  slug: atlas-kitchen-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-profile-api-openapi.yml
- filename: atlas-kitchen-sign-in-api-openapi.yml
  format: yaml
  label: Atlas Sign in API
  slug: atlas-kitchen-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-sign-in-api-openapi.yml
- filename: atlas-kitchen-stocks-api-openapi.yml
  format: yaml
  label: Atlas Stocks API
  slug: atlas-kitchen-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-stocks-api-openapi.yml
- filename: atlas-kitchen-tables-api-openapi.yml
  format: yaml
  label: Atlas Tables API
  slug: atlas-kitchen-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-tables-api-openapi.yml
- filename: atlas-kitchen-timeslots-api-openapi.yml
  format: yaml
  label: Atlas Timeslots API
  slug: atlas-kitchen-timeslots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-timeslots-api-openapi.yml
- filename: atlas-kitchen-users-api-openapi.yml
  format: yaml
  label: Atlas Users API
  slug: atlas-kitchen-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-users-api-openapi.yml
- filename: atlas-kitchen-orders-api-openapi.yml
  format: yaml
  label: Atlas Orders API
  slug: atlas-kitchen-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-orders-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Atlas Authentication
name_suffix: Authentication
oauth_flows: []
overview: Atlas secures its APIs with apiKey across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Atlas
provider_slug: atlas-kitchen
scheme_count: 4
schemes:
- description: Merchant storefront identifier. Provided during onboarding.
  in: header
  name: channelId
  parameter: X-Channel-Id
  sources:
  - openapi/atlas-kitchen-accounts-openapi.yml
  - openapi/atlas-kitchen-storefront-openapi.yml
  type: apiKey
- description: Diner session identifier from the Storefront API's `GET /channel`. Log in returns a new one.
  in: header
  name: sessionId
  parameter: X-Session-Id
  sources:
  - openapi/atlas-kitchen-accounts-openapi.yml
  - openapi/atlas-kitchen-storefront-openapi.yml
  type: apiKey
- description: Your API key provided during onboarding. Example `c2fb5ae6ea99c37d...`
  in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/atlas-kitchen-admin-openapi.yml
  type: apiKey
- description: Your numeric merchant ID. Example `1`
  in: header
  name: merchantId
  parameter: X-Merchant-Id
  sources:
  - openapi/atlas-kitchen-admin-openapi.yml
  type: apiKey
slug: atlas-kitchen-authentication
source_filename: atlas-kitchen-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://help.atlas.kitchen/connect/admin-api/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: channelId\n  type: apiKey\n  in: header\n  parameter: X-Channel-Id\n  description: Merchant storefront identifier. Provided during onboarding.\n  sources:\n  - openapi/atlas-kitchen-accounts-openapi.yml\n  - openapi/atlas-kitchen-storefront-openapi.yml\n- name: sessionId\n  type: apiKey\n  in: header\n  parameter: X-Session-Id\n  description: Diner session identifier from the Storefront API's `GET /channel`. Log in returns a new\n    one.\n  sources:\n  - openapi/atlas-kitchen-accounts-openapi.yml\n  - openapi/atlas-kitchen-storefront-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Your API key provided during onboarding. Example `c2fb5ae6ea99c37d...`\n  sources:\n  - openapi/atlas-kitchen-admin-openapi.yml\n- name: merchantId\n  type: apiKey\n\
  \  in: header\n  parameter: X-Merchant-Id\n  description: Your numeric merchant ID. Example `1`\n  sources:\n  - openapi/atlas-kitchen-admin-openapi.yml\ndocs: https://help.atlas.kitchen/connect/admin-api/authentication\nnotes:\n  storefront_accounts: X-Channel-Id is \"a fixed identifier, not a secret\" received at merchant onboarding.\n    GET /channel is the only endpoint that creates a session and returns X-Session-Id; other endpoints\n    without it return 401. Read-only endpoints (menus, stocks, timeslots, availabilities, announcements,\n    banners, popups) work with just X-Channel-Id.\n  diner_sign_in: Diners sign in with a one-time 6-digit login code sent by WhatsApp or email (request_otp,\n    signup, login); log in returns a new X-Session-Id and the old one stops working.\n  admin: The Admin API is a paid feature. Tokens are generated in the Merchant Portal (portal.atlas.kitchen/atlas-connect/api-tokens),\n    shown in plaintext only once, and revocable from the portal. Every\
  \ request carries X-Api-Key and X-Merchant-Id.\n  webhooks: 'Outbound webhooks authenticate to the receiver with either a Bearer token (Authorization:\n    Bearer <token>) or a custom header name/value configured in the portal. No payload signature is documented.'\ndocs_pages:\n- https://help.atlas.kitchen/connect/storefront-api/authentication\n- https://help.atlas.kitchen/connect/accounts-api/authentication\n- https://help.atlas.kitchen/connect/admin-api/authentication\n"
source_yaml_url: https://artifacts.apis.io/atlas-kitchen/authentication/atlas-kitchen-authentication.yml
summary_line: apiKey · 4 schemes
tags:
- Company
- Restaurant
- Point-of-Sale
- Online Ordering
- Food and Beverage
- Loyalty
- Webhook
- Singapore
---
