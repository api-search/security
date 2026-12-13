---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sherweb-com-customercatalogs-api-openapi.yml
  format: yaml
  label: Sherweb Customer Catalogs API
  slug: sherweb-com-customercatalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customercatalogs-api-openapi.yml
- filename: sherweb-com-customerplatforms-api-openapi.yml
  format: yaml
  label: Sherweb Customer Platforms API
  slug: sherweb-com-customerplatforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customerplatforms-api-openapi.yml
- filename: sherweb-com-customers-api-openapi.yml
  format: yaml
  label: Sherweb Customers API
  slug: sherweb-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customers-api-openapi.yml
- filename: sherweb-com-oidc-api-openapi.yml
  format: yaml
  label: Sherweb Oidc API
  slug: sherweb-com-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-oidc-api-openapi.yml
- filename: sherweb-com-orders-api-openapi.yml
  format: yaml
  label: Sherweb Orders API
  slug: sherweb-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-orders-api-openapi.yml
- filename: sherweb-com-payablecharges-api-openapi.yml
  format: yaml
  label: Sherweb Payable Charges API
  slug: sherweb-com-payablecharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-payablecharges-api-openapi.yml
- filename: sherweb-com-platforms-api-openapi.yml
  format: yaml
  label: Sherweb Platforms API
  slug: sherweb-com-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-platforms-api-openapi.yml
- filename: sherweb-com-products-api-openapi.yml
  format: yaml
  label: Sherweb Products API
  slug: sherweb-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-products-api-openapi.yml
- filename: sherweb-com-receivablecharges-api-openapi.yml
  format: yaml
  label: Sherweb Receivable Charges API
  slug: sherweb-com-receivablecharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-receivablecharges-api-openapi.yml
- filename: sherweb-com-subscriptions-api-openapi.yml
  format: yaml
  label: Sherweb Subscriptions API
  slug: sherweb-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-subscriptions-api-openapi.yml
- filename: sherweb-com-tracking-api-openapi.yml
  format: yaml
  label: Sherweb Tracking API
  slug: sherweb-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-tracking-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sherweb Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sherweb secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sherweb
provider_slug: sherweb-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'Enter your bearer token in the format: Bearer {token}'
  name: bearer
  scheme: bearer
  sources:
  - openapi/sherweb-com-distributor-api-openapi.yml
  - openapi/sherweb-com-service-provider-api-beta-api-openapi.yml
  type: http
slug: sherweb-com-authentication
source_filename: sherweb-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sherweb-com-distributor-api-openapi.yml, openapi/sherweb-com-service-provider-api-beta-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Enter your bearer token in the format: Bearer {token}'\n  sources:\n  - openapi/sherweb-com-distributor-api-openapi.yml\n  - openapi/sherweb-com-service-provider-api-beta-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sherweb-com/authentication/sherweb-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Cloud Distribution
- Marketplace
- Managed Service Providers
- Professional Services
- Security Solutions
- Billing Automation
---
