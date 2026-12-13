---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tip4serv-com-checkout-api-openapi.yml
  format: yaml
  label: Tip4Serv Checkout API
  slug: tip4serv-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-checkout-api-openapi.yml
- filename: tip4serv-com-customers-api-openapi.yml
  format: yaml
  label: Tip4Serv Customers API
  slug: tip4serv-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-customers-api-openapi.yml
- filename: tip4serv-com-discounts-api-openapi.yml
  format: yaml
  label: Tip4Serv Discounts API
  slug: tip4serv-com-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-discounts-api-openapi.yml
- filename: tip4serv-com-discounts-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Discounts (User) API
  slug: tip4serv-com-discounts-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-discounts-user-api-openapi.yml
- filename: tip4serv-com-partner-connect-api-openapi.yml
  format: yaml
  label: Tip4Serv Partner Connect API
  slug: tip4serv-com-partner-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-partner-connect-api-openapi.yml
- filename: tip4serv-com-payments-api-openapi.yml
  format: yaml
  label: Tip4Serv Payments API
  slug: tip4serv-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-payments-api-openapi.yml
- filename: tip4serv-com-payments-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Payments (User) API
  slug: tip4serv-com-payments-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-payments-user-api-openapi.yml
- filename: tip4serv-com-products-api-openapi.yml
  format: yaml
  label: Tip4Serv Products API
  slug: tip4serv-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-products-api-openapi.yml
- filename: tip4serv-com-servers-api-openapi.yml
  format: yaml
  label: Tip4Serv Servers API
  slug: tip4serv-com-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-servers-api-openapi.yml
- filename: tip4serv-com-store-api-openapi.yml
  format: yaml
  label: Tip4Serv Store API
  slug: tip4serv-com-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-store-api-openapi.yml
- filename: tip4serv-com-subscriptions-api-openapi.yml
  format: yaml
  label: Tip4Serv Subscriptions API
  slug: tip4serv-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-subscriptions-api-openapi.yml
- filename: tip4serv-com-subscriptions-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Subscriptions (User) API
  slug: tip4serv-com-subscriptions-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-subscriptions-user-api-openapi.yml
- filename: tip4serv-com-user-api-openapi.yml
  format: yaml
  label: Tip4Serv User API
  slug: tip4serv-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-user-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tip4Serv Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tip4Serv secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tip4Serv
provider_slug: tip4serv-com
scheme_count: 1
schemes:
- bearerFormat: JWT or Partner API key
  description: Use a Tip4Serv JWT for standard store access, or a Partner API key as a Bearer token for Partner Connect. Partner Connect operations also require the `store_id` and `integration_key` query parameters and the relevant seller-approved permission.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tip4serv-com-openapi.json
  type: http
slug: tip4serv-com-authentication
source_filename: tip4serv-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/tip4serv-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT or Partner API key\n  description: Use a Tip4Serv JWT for standard store access, or a Partner API key as a Bearer\n    token for Partner Connect. Partner Connect operations also require the `store_id` and `integration_key`\n    query parameters and the relevant seller-approved permission.\n  sources:\n  - openapi/tip4serv-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tip4serv-com/authentication/tip4serv-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Gaming
- Monetization
- E-Commerce
- Platform
---
