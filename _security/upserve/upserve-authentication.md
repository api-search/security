---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: upserve-cashier-payments-api-openapi.yml
  format: yaml
  label: Upserve Cashier Payments API
  slug: upserve-cashier-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-cashier-payments-api-openapi.yml
- filename: upserve-categories-api-openapi.yml
  format: yaml
  label: Upserve Categories API
  slug: upserve-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-categories-api-openapi.yml
- filename: upserve-checks-api-openapi.yml
  format: yaml
  label: Upserve Checks API
  slug: upserve-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-checks-api-openapi.yml
- filename: upserve-day-parts-api-openapi.yml
  format: yaml
  label: Upserve Day Parts API
  slug: upserve-day-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-day-parts-api-openapi.yml
- filename: upserve-employees-api-openapi.yml
  format: yaml
  label: Upserve Employees API
  slug: upserve-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-employees-api-openapi.yml
- filename: upserve-items-api-openapi.yml
  format: yaml
  label: Upserve Items API
  slug: upserve-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-items-api-openapi.yml
- filename: upserve-menu-api-openapi.yml
  format: yaml
  label: Upserve Menu API
  slug: upserve-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-menu-api-openapi.yml
- filename: upserve-modifiers-api-openapi.yml
  format: yaml
  label: Upserve Modifiers API
  slug: upserve-modifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-modifiers-api-openapi.yml
- filename: upserve-orders-api-openapi.yml
  format: yaml
  label: Upserve Orders API
  slug: upserve-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-orders-api-openapi.yml
- filename: upserve-payment-auth-api-openapi.yml
  format: yaml
  label: Upserve Payment Auth API
  slug: upserve-payment-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-payment-auth-api-openapi.yml
- filename: upserve-refunds-api-openapi.yml
  format: yaml
  label: Upserve Refunds API
  slug: upserve-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-refunds-api-openapi.yml
- filename: upserve-tables-api-openapi.yml
  format: yaml
  label: Upserve Tables API
  slug: upserve-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-tables-api-openapi.yml
- filename: upserve-tax-api-openapi.yml
  format: yaml
  label: Upserve Tax API
  slug: upserve-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-tax-api-openapi.yml
- filename: upserve-timesheets-api-openapi.yml
  format: yaml
  label: Upserve Timesheets API
  slug: upserve-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-timesheets-api-openapi.yml
- filename: upserve-trading-day-api-openapi.yml
  format: yaml
  label: Upserve Trading Day API
  slug: upserve-trading-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-trading-day-api-openapi.yml
- filename: upserve-zones-api-openapi.yml
  format: yaml
  label: Upserve Zones API
  slug: upserve-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-zones-api-openapi.yml
- filename: upserve-webhooks-api-openapi.yml
  format: yaml
  label: Upserve Webhooks API
  slug: upserve-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Upserve Authentication
name_suffix: Authentication
oauth_flows: []
overview: Upserve secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Upserve
provider_slug: upserve
scheme_count: 3
schemes:
- description: Your own integration API key issued by the Upserve POS team
  in: header
  name: X-Breadcrumb-API-Key
  parameter: X-Breadcrumb-API-Key
  sources:
  - openapi/upserve-checks-openapi.yml
  - openapi/upserve-online-ordering-openapi.yml
  - openapi/upserve-pos-openapi.yml
  type: apiKey
- description: The username for the specific restaurant for which data is required.
  in: header
  name: X-Breadcrumb-Username
  parameter: X-Breadcrumb-Username
  sources:
  - openapi/upserve-checks-openapi.yml
  - openapi/upserve-online-ordering-openapi.yml
  - openapi/upserve-pos-openapi.yml
  type: apiKey
- description: The password associated with the given username.
  in: header
  name: X-Breadcrumb-Password
  parameter: X-Breadcrumb-Password
  sources:
  - openapi/upserve-checks-openapi.yml
  - openapi/upserve-online-ordering-openapi.yml
  - openapi/upserve-pos-openapi.yml
  type: apiKey
slug: upserve-authentication
source_filename: upserve-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api-docs.upserve.com/bc/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: X-Breadcrumb-API-Key\n  type: apiKey\n  in: header\n  parameter: X-Breadcrumb-API-Key\n  description: Your own integration API key issued by the Upserve POS team\n  sources:\n  - openapi/upserve-checks-openapi.yml\n  - openapi/upserve-online-ordering-openapi.yml\n  - openapi/upserve-pos-openapi.yml\n- name: X-Breadcrumb-Username\n  type: apiKey\n  in: header\n  parameter: X-Breadcrumb-Username\n  description: The username for the specific restaurant for which data is required.\n  sources:\n  - openapi/upserve-checks-openapi.yml\n  - openapi/upserve-online-ordering-openapi.yml\n  - openapi/upserve-pos-openapi.yml\n- name: X-Breadcrumb-Password\n  type: apiKey\n  in: header\n  parameter: X-Breadcrumb-Password\n  description: The password associated with the given username.\n  sources:\n  - openapi/upserve-checks-openapi.yml\n\
  \  - openapi/upserve-online-ordering-openapi.yml\n  - openapi/upserve-pos-openapi.yml\ndocs: https://api-docs.upserve.com/bc/\nderived_from: openapi/upserve-checks-openapi.yml, openapi/upserve-online-ordering-openapi.yml, openapi/upserve-pos-openapi.yml\nnotes: 'Docs ''Authentication'' section (identical on all three Redoc references): all three headers are sent on every request. X-Breadcrumb-API-Key is the partner''s integration key issued by the Upserve POS team; X-Breadcrumb-Username / X-Breadcrumb-Password are per-restaurant API credentials that the restaurant finds in Settings > Integration Partners and is expected to provide to the partner. No OAuth; access is granted only after completing the partner form / business development contact.'\ndocs_quote: 'This API uses API Key authorization via headers. Please include the following headers in each request:'\ncredential_issuance: To get started, complete our partner form or contact our business development team.\ndocs_also:\n- https://api-docs.upserve.com/olo/\n\
  - https://api-docs.upserve.com/ecc/\n"
source_yaml_url: https://artifacts.apis.io/upserve/authentication/upserve-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- Restaurant
- Point-of-Sale
- Payments
- Hospitality
- Restaurant Analytics
- Online Ordering
---
