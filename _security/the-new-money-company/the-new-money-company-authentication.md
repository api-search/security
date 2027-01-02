---
anonymous_access: false
api_key_in: []
api_specs:
- filename: the-new-money-company-cash-balances-api-openapi.yml
  format: yaml
  label: The New Money Company Cash Balances API
  slug: the-new-money-company-cash-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-cash-balances-api-openapi.yml
- filename: the-new-money-company-companies-entities-api-openapi.yml
  format: yaml
  label: The New Money Company Companies/Entities API
  slug: the-new-money-company-companies-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-companies-entities-api-openapi.yml
- filename: the-new-money-company-disbursements-api-openapi.yml
  format: yaml
  label: The New Money Company Disbursements API
  slug: the-new-money-company-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-disbursements-api-openapi.yml
- filename: the-new-money-company-invoices-api-openapi.yml
  format: yaml
  label: The New Money Company Invoices API
  slug: the-new-money-company-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-invoices-api-openapi.yml
- filename: the-new-money-company-orders-api-openapi.yml
  format: yaml
  label: The New Money Company Orders API
  slug: the-new-money-company-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-orders-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: The New Money Company Authentication
name_suffix: Authentication
oauth_flows: []
overview: The New Money Company secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: The New Money Company
provider_slug: the-new-money-company
scheme_count: 1
schemes:
- description: Use the company id (c_xxxxx) as the username and the API key as the password
  docs_statement: HTTP Basic Authentication with company ID as the username and the API key as the password
  key_location: The sending company ID is available on the dashboard (control.newmoneycompany.com)
  name: api_key
  scheme: basic
  sources:
  - openapi/the-new-money-company-new-money-company-api-openapi.yml
  - https://docs.newmoneycompany.com/docs/new-money-company-metal-guide.md
  type: http
slug: the-new-money-company-authentication
source_filename: the-new-money-company-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.newmoneycompany.com/docs/new-money-company-metal-guide.md\ndocs: https://docs.newmoneycompany.com/docs/new-money-company-metal-guide.md\nsummary:\n  types:\n  - http\nschemes:\n- name: api_key\n  type: http\n  scheme: basic\n  description: Use the company id (c_xxxxx) as the username and the API key as the password\n  docs_statement: HTTP Basic Authentication with company ID as the username and the API key as the password\n  key_location: The sending company ID is available on the dashboard (control.newmoneycompany.com)\n  sources:\n  - openapi/the-new-money-company-new-money-company-api-openapi.yml\n  - https://docs.newmoneycompany.com/docs/new-money-company-metal-guide.md\n"
source_yaml_url: https://artifacts.apis.io/the-new-money-company/authentication/the-new-money-company-authentication.yml
summary_line: http · 1 scheme
tags:
- Trade Credit
- Global Payments
- Supply Chain Finance
- Invoicing
- Payouts
- Order Management
- Fintech
- Accounts Receivable
---
