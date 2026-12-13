---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: housecall-pro-companies-api-openapi.yml
  format: yaml
  label: Housecall Pro Companies API
  slug: housecall-pro-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-companies-api-openapi.yml
- filename: housecall-pro-customers-api-openapi.yml
  format: yaml
  label: Housecall Pro Customers API
  slug: housecall-pro-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-customers-api-openapi.yml
- filename: housecall-pro-employees-api-openapi.yml
  format: yaml
  label: Housecall Pro Employees API
  slug: housecall-pro-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-employees-api-openapi.yml
- filename: housecall-pro-estimates-api-openapi.yml
  format: yaml
  label: Housecall Pro Estimates API
  slug: housecall-pro-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-estimates-api-openapi.yml
- filename: housecall-pro-invoices-api-openapi.yml
  format: yaml
  label: Housecall Pro Invoices API
  slug: housecall-pro-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-invoices-api-openapi.yml
- filename: housecall-pro-jobs-api-openapi.yml
  format: yaml
  label: Housecall Pro Jobs API
  slug: housecall-pro-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-jobs-api-openapi.yml
- filename: housecall-pro-leads-api-openapi.yml
  format: yaml
  label: Housecall Pro Leads API
  slug: housecall-pro-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-leads-api-openapi.yml
- filename: housecall-pro-line-items-api-openapi.yml
  format: yaml
  label: Housecall Pro Line Items API
  slug: housecall-pro-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-line-items-api-openapi.yml
- filename: housecall-pro-payments-api-openapi.yml
  format: yaml
  label: Housecall Pro Payments API
  slug: housecall-pro-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-payments-api-openapi.yml
- filename: housecall-pro-schedule-items-api-openapi.yml
  format: yaml
  label: Housecall Pro Schedule Items API
  slug: housecall-pro-schedule-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-schedule-items-api-openapi.yml
- filename: housecall-pro-webhooks-api-openapi.yml
  format: yaml
  label: Housecall Pro Webhooks API
  slug: housecall-pro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Housecall Pro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Housecall Pro secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Housecall Pro
provider_slug: housecall-pro
scheme_count: 2
schemes:
- bearerFormat: API Key
  description: Bearer token using the API key generated from the MAX-plan App Store API card.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/housecall-pro-companies-api-openapi.yml
  - openapi/housecall-pro-customers-api-openapi.yml
  - openapi/housecall-pro-employees-api-openapi.yml
  - openapi/housecall-pro-estimates-api-openapi.yml
  - openapi/housecall-pro-invoices-api-openapi.yml
  - openapi/housecall-pro-jobs-api-openapi.yml
  - openapi/housecall-pro-leads-api-openapi.yml
  - openapi/housecall-pro-line-items-api-openapi.yml
  - openapi/housecall-pro-payments-api-openapi.yml
  - openapi/housecall-pro-schedule-items-api-openapi.yml
  - openapi/housecall-pro-webhooks-api-openapi.yml
  type: http
- description: 'API key passed as `Authorization: Token {key}`.'
  in: header
  name: apiKey
  parameter: Authorization
  sources:
  - openapi/housecall-pro-companies-api-openapi.yml
  - openapi/housecall-pro-customers-api-openapi.yml
  - openapi/housecall-pro-employees-api-openapi.yml
  - openapi/housecall-pro-estimates-api-openapi.yml
  - openapi/housecall-pro-invoices-api-openapi.yml
  - openapi/housecall-pro-jobs-api-openapi.yml
  - openapi/housecall-pro-leads-api-openapi.yml
  - openapi/housecall-pro-line-items-api-openapi.yml
  - openapi/housecall-pro-payments-api-openapi.yml
  - openapi/housecall-pro-schedule-items-api-openapi.yml
  - openapi/housecall-pro-webhooks-api-openapi.yml
  type: apiKey
slug: housecall-pro-authentication
source_filename: housecall-pro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/housecall-pro-companies-api-openapi.yml, openapi/housecall-pro-customers-api-openapi.yml,\n  openapi/housecall-pro-employees-api-openapi.yml, openapi/housecall-pro-estimates-api-openapi.yml,\n  openapi/housecall-pro-invoices-api-openapi.yml, openapi/housecall-pro-jobs-api-openapi.yml,\n  openapi/housecall-pro-leads-api-openapi.yml, openapi/housecall-pro-line-items-api-openapi.yml,\n  openapi/housecall-pro-payments-api-openapi.yml, openapi/housecall-pro-schedule-items-api-openapi.yml,\n  openapi/housecall-pro-webhooks-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: Bearer token using the API key generated from the MAX-plan App Store API card.\n  sources:\n  - openapi/housecall-pro-companies-api-openapi.yml\n  - openapi/housecall-pro-customers-api-openapi.yml\n  - openapi/housecall-pro-employees-api-openapi.yml\n\
  \  - openapi/housecall-pro-estimates-api-openapi.yml\n  - openapi/housecall-pro-invoices-api-openapi.yml\n  - openapi/housecall-pro-jobs-api-openapi.yml\n  - openapi/housecall-pro-leads-api-openapi.yml\n  - openapi/housecall-pro-line-items-api-openapi.yml\n  - openapi/housecall-pro-payments-api-openapi.yml\n  - openapi/housecall-pro-schedule-items-api-openapi.yml\n  - openapi/housecall-pro-webhooks-api-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'API key passed as `Authorization: Token {key}`.'\n  sources:\n  - openapi/housecall-pro-companies-api-openapi.yml\n  - openapi/housecall-pro-customers-api-openapi.yml\n  - openapi/housecall-pro-employees-api-openapi.yml\n  - openapi/housecall-pro-estimates-api-openapi.yml\n  - openapi/housecall-pro-invoices-api-openapi.yml\n  - openapi/housecall-pro-jobs-api-openapi.yml\n  - openapi/housecall-pro-leads-api-openapi.yml\n  - openapi/housecall-pro-line-items-api-openapi.yml\n  - openapi/housecall-pro-payments-api-openapi.yml\n\
  \  - openapi/housecall-pro-schedule-items-api-openapi.yml\n  - openapi/housecall-pro-webhooks-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/housecall-pro/authentication/housecall-pro-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Home Services
- Field Service Management
- Scheduling
- Dispatching
- Invoicing
- Payments
- HVAC
- Plumbing
- Electrical
- Cleaning
- Landscaping
- Pest Control
- Software-as-a-Service
---
