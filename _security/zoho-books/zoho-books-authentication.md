---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zoho-books-contacts-api-openapi.yml
  format: yaml
  label: Zoho Books Contacts API
  slug: zoho-books-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-books/openapi/zoho-books-contacts-api-openapi.yml
- filename: zoho-books-invoices-api-openapi.yml
  format: yaml
  label: Zoho Books Invoices API
  slug: zoho-books-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-books/openapi/zoho-books-invoices-api-openapi.yml
- filename: zoho-books-items-api-openapi.yml
  format: yaml
  label: Zoho Books Items API
  slug: zoho-books-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-books/openapi/zoho-books-items-api-openapi.yml
- filename: zoho-books-organizations-api-openapi.yml
  format: yaml
  label: Zoho Books Organizations API
  slug: zoho-books-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-books/openapi/zoho-books-organizations-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zoho Books Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zoho Books secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Zoho Books
provider_slug: zoho-books
scheme_count: 1
schemes:
- description: 'OAuth 2.0 access token sent as ''Authorization: Zoho-oauthtoken {access_token}''.'
  in: header
  name: ZohoOAuth
  parameter: Authorization
  sources:
  - openapi/zoho-books-contacts-api-openapi.yml
  - openapi/zoho-books-invoices-api-openapi.yml
  - openapi/zoho-books-items-api-openapi.yml
  - openapi/zoho-books-organizations-api-openapi.yml
  type: apiKey
slug: zoho-books-authentication
source_filename: zoho-books-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/zoho-books-contacts-api-openapi.yml, openapi/zoho-books-invoices-api-openapi.yml,\n  openapi/zoho-books-items-api-openapi.yml, openapi/zoho-books-organizations-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ZohoOAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'OAuth 2.0 access token sent as ''Authorization: Zoho-oauthtoken {access_token}''.'\n  sources:\n  - openapi/zoho-books-contacts-api-openapi.yml\n  - openapi/zoho-books-invoices-api-openapi.yml\n  - openapi/zoho-books-items-api-openapi.yml\n  - openapi/zoho-books-organizations-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zoho-books/authentication/zoho-books-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Accounting
- Bookkeeping
- Invoicing
- Expenses
- Banking
- Small Business
- GST
- VAT
- Zoho
---
