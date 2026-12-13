---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zoho-invoice-contacts-api-openapi.yml
  format: yaml
  label: Zoho Invoice Contacts API
  slug: zoho-invoice-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-contacts-api-openapi.yml
- filename: zoho-invoice-credit-notes-api-openapi.yml
  format: yaml
  label: Zoho Invoice Credit Notes API
  slug: zoho-invoice-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-credit-notes-api-openapi.yml
- filename: zoho-invoice-estimates-api-openapi.yml
  format: yaml
  label: Zoho Invoice Estimates API
  slug: zoho-invoice-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-estimates-api-openapi.yml
- filename: zoho-invoice-invoices-api-openapi.yml
  format: yaml
  label: Zoho Invoice Invoices API
  slug: zoho-invoice-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-invoices-api-openapi.yml
- filename: zoho-invoice-organizations-api-openapi.yml
  format: yaml
  label: Zoho Invoice Organizations API
  slug: zoho-invoice-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-organizations-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zoho Invoice Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zoho Invoice secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Zoho Invoice
provider_slug: zoho-invoice
scheme_count: 1
schemes:
- description: 'OAuth 2.0 access token sent as ''Authorization: Zoho-oauthtoken {access_token}''. An Organization ID header is also required.'
  in: header
  name: ZohoOAuth
  parameter: Authorization
  sources:
  - openapi/zoho-invoice-contacts-api-openapi.yml
  - openapi/zoho-invoice-credit-notes-api-openapi.yml
  - openapi/zoho-invoice-estimates-api-openapi.yml
  - openapi/zoho-invoice-invoices-api-openapi.yml
  - openapi/zoho-invoice-organizations-api-openapi.yml
  type: apiKey
slug: zoho-invoice-authentication
source_filename: zoho-invoice-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/zoho-invoice-contacts-api-openapi.yml, openapi/zoho-invoice-credit-notes-api-openapi.yml,\n  openapi/zoho-invoice-estimates-api-openapi.yml, openapi/zoho-invoice-invoices-api-openapi.yml,\n  openapi/zoho-invoice-organizations-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ZohoOAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'OAuth 2.0 access token sent as ''Authorization: Zoho-oauthtoken {access_token}''.\n    An Organization ID header is also required.'\n  sources:\n  - openapi/zoho-invoice-contacts-api-openapi.yml\n  - openapi/zoho-invoice-credit-notes-api-openapi.yml\n  - openapi/zoho-invoice-estimates-api-openapi.yml\n  - openapi/zoho-invoice-invoices-api-openapi.yml\n  - openapi/zoho-invoice-organizations-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zoho-invoice/authentication/zoho-invoice-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Invoicing
- Accounting
- Small Business
- Billing
- Expense Tracking
- Software-as-a-Service
---
