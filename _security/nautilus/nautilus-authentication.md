---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nautilus-analytics-api-openapi.yml
  format: yaml
  label: Nautilus Analytics API
  slug: nautilus-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-analytics-api-openapi.yml
- filename: nautilus-automations-api-openapi.yml
  format: yaml
  label: Nautilus Automations API
  slug: nautilus-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-automations-api-openapi.yml
- filename: nautilus-cancellations-api-openapi.yml
  format: yaml
  label: Nautilus Cancellations API
  slug: nautilus-cancellations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-cancellations-api-openapi.yml
- filename: nautilus-cases-api-openapi.yml
  format: yaml
  label: Nautilus Cases API
  slug: nautilus-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-cases-api-openapi.yml
- filename: nautilus-checkout-links-api-openapi.yml
  format: yaml
  label: Nautilus Checkout links API
  slug: nautilus-checkout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-checkout-links-api-openapi.yml
- filename: nautilus-contact-lists-api-openapi.yml
  format: yaml
  label: Nautilus Contact lists API
  slug: nautilus-contact-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-contact-lists-api-openapi.yml
- filename: nautilus-contacts-api-openapi.yml
  format: yaml
  label: Nautilus Contacts API
  slug: nautilus-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-contacts-api-openapi.yml
- filename: nautilus-contract-api-openapi.yml
  format: yaml
  label: Nautilus Contract API
  slug: nautilus-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-contract-api-openapi.yml
- filename: nautilus-forms-api-openapi.yml
  format: yaml
  label: Nautilus Forms API
  slug: nautilus-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-forms-api-openapi.yml
- filename: nautilus-inventory-api-openapi.yml
  format: yaml
  label: Nautilus Inventory API
  slug: nautilus-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-inventory-api-openapi.yml
- filename: nautilus-legacy-api-openapi.yml
  format: yaml
  label: Nautilus Legacy API
  slug: nautilus-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-legacy-api-openapi.yml
- filename: nautilus-links-api-openapi.yml
  format: yaml
  label: Nautilus Links API
  slug: nautilus-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-links-api-openapi.yml
- filename: nautilus-marketing-api-openapi.yml
  format: yaml
  label: Nautilus Marketing API
  slug: nautilus-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-marketing-api-openapi.yml
- filename: nautilus-messaging-api-openapi.yml
  format: yaml
  label: Nautilus Messaging API
  slug: nautilus-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-messaging-api-openapi.yml
- filename: nautilus-pos-api-openapi.yml
  format: yaml
  label: Nautilus POS API
  slug: nautilus-pos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-pos-api-openapi.yml
- filename: nautilus-products-api-openapi.yml
  format: yaml
  label: Nautilus Products API
  slug: nautilus-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-products-api-openapi.yml
- filename: nautilus-purchases-api-openapi.yml
  format: yaml
  label: Nautilus Purchases API
  slug: nautilus-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-purchases-api-openapi.yml
- filename: nautilus-reports-api-openapi.yml
  format: yaml
  label: Nautilus Reports API
  slug: nautilus-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-reports-api-openapi.yml
- filename: nautilus-reviews-api-openapi.yml
  format: yaml
  label: Nautilus Reviews API
  slug: nautilus-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-reviews-api-openapi.yml
- filename: nautilus-sites-api-openapi.yml
  format: yaml
  label: Nautilus Sites API
  slug: nautilus-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-sites-api-openapi.yml
- filename: nautilus-surveys-api-openapi.yml
  format: yaml
  label: Nautilus Surveys API
  slug: nautilus-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-surveys-api-openapi.yml
- filename: nautilus-vouchers-api-openapi.yml
  format: yaml
  label: Nautilus Vouchers API
  slug: nautilus-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilus/openapi/nautilus-vouchers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Nautilus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nautilus secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nautilus
provider_slug: nautilus
scheme_count: 1
schemes:
- bearerFormat: Clerk tenant API key
  description: Clerk tenant API key. The organizationId encoded by the key is the exact and only tenant scope.
  name: tenantApiKey
  scheme: bearer
  sources:
  - openapi/nautilus-openapi.json
  type: http
slug: nautilus-authentication
source_filename: nautilus-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/nautilus-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: tenantApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: Clerk tenant API key\n  description: Clerk tenant API key. The organizationId encoded by the key is the exact and\n    only tenant scope.\n  sources:\n  - openapi/nautilus-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/nautilus/authentication/nautilus-authentication.yml
summary_line: http · 1 scheme
tags:
- Car Wash Software
- CRM
- Marketing Automation
- POS Integration
- AI Analytics
---
