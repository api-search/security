---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getaround-cars-api-openapi.yml
  format: yaml
  label: Getaround Cars API
  slug: getaround-cars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-cars-api-openapi.yml
- filename: getaround-checkouts-api-openapi.yml
  format: yaml
  label: Getaround Checkouts API
  slug: getaround-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-checkouts-api-openapi.yml
- filename: getaround-driverinvoicingdata-api-openapi.yml
  format: yaml
  label: Getaround Driver Invoicing Data API
  slug: getaround-driverinvoicingdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-driverinvoicingdata-api-openapi.yml
- filename: getaround-invoices-api-openapi.yml
  format: yaml
  label: Getaround Invoices API
  slug: getaround-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-invoices-api-openapi.yml
- filename: getaround-messages-api-openapi.yml
  format: yaml
  label: Getaround Messages API
  slug: getaround-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-messages-api-openapi.yml
- filename: getaround-payouts-api-openapi.yml
  format: yaml
  label: Getaround Payouts API
  slug: getaround-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-payouts-api-openapi.yml
- filename: getaround-rentals-api-openapi.yml
  format: yaml
  label: Getaround Rentals API
  slug: getaround-rentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-rentals-api-openapi.yml
- filename: getaround-unavailabilities-api-openapi.yml
  format: yaml
  label: Getaround Unavailabilities API
  slug: getaround-unavailabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-unavailabilities-api-openapi.yml
- filename: getaround-users-api-openapi.yml
  format: yaml
  label: Getaround Users API
  slug: getaround-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-users-api-openapi.yml
- filename: getaround-check-ins-api-openapi.yml
  format: yaml
  label: Getaround Check Ins API
  slug: getaround-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-check-ins-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Getaround Authentication
name_suffix: Authentication
oauth_flows: []
overview: Getaround secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Getaround
provider_slug: getaround
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/getaround-owner-openapi.json
  type: http
slug: getaround-authentication
source_filename: getaround-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/getaround-owner-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/getaround-owner-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/getaround/authentication/getaround-authentication.yml
summary_line: http · 1 scheme
tags:
- Car Sharing
- Mobility
- Connected Vehicles
- Fleet Management
- Peer-to-Peer
- Discontinued
- Defunct
---
