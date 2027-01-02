---
anonymous_access: false
api_key_in: []
api_specs:
- filename: accept-blue-apple-session-api-openapi.yml
  format: yaml
  label: accept.blue Apple Session API
  slug: accept-blue-apple-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-apple-session-api-openapi.yml
- filename: accept-blue-batches-api-openapi.yml
  format: yaml
  label: accept.blue Batches API
  slug: accept-blue-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-batches-api-openapi.yml
- filename: accept-blue-categories-api-openapi.yml
  format: yaml
  label: accept.blue Categories API
  slug: accept-blue-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-categories-api-openapi.yml
- filename: accept-blue-customers-api-openapi.yml
  format: yaml
  label: accept.blue Customers API
  slug: accept-blue-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-customers-api-openapi.yml
- filename: accept-blue-invoice-products-api-openapi.yml
  format: yaml
  label: accept.blue Invoice Products API
  slug: accept-blue-invoice-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-invoice-products-api-openapi.yml
- filename: accept-blue-invoices-api-openapi.yml
  format: yaml
  label: accept.blue Invoices API
  slug: accept-blue-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-invoices-api-openapi.yml
- filename: accept-blue-merchant-source-keys-api-openapi.yml
  format: yaml
  label: accept.blue Merchant Source Keys API
  slug: accept-blue-merchant-source-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-merchant-source-keys-api-openapi.yml
- filename: accept-blue-merchants-api-openapi.yml
  format: yaml
  label: accept.blue Merchants API
  slug: accept-blue-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-merchants-api-openapi.yml
- filename: accept-blue-payment-methods-api-openapi.yml
  format: yaml
  label: accept.blue Payment Methods API
  slug: accept-blue-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-payment-methods-api-openapi.yml
- filename: accept-blue-payment-pages-api-openapi.yml
  format: yaml
  label: accept.blue Payment Pages API
  slug: accept-blue-payment-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-payment-pages-api-openapi.yml
- filename: accept-blue-processing-charges-api-openapi.yml
  format: yaml
  label: accept.blue Processing Charges API
  slug: accept-blue-processing-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-processing-charges-api-openapi.yml
- filename: accept-blue-processing-credit-api-openapi.yml
  format: yaml
  label: accept.blue Processing Credit API
  slug: accept-blue-processing-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-processing-credit-api-openapi.yml
- filename: accept-blue-products-api-openapi.yml
  format: yaml
  label: accept.blue Products API
  slug: accept-blue-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-products-api-openapi.yml
- filename: accept-blue-recurring-schedules-api-openapi.yml
  format: yaml
  label: accept.blue Recurring Schedules API
  slug: accept-blue-recurring-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-recurring-schedules-api-openapi.yml
- filename: accept-blue-saved-cards-api-openapi.yml
  format: yaml
  label: accept.blue Saved Cards API
  slug: accept-blue-saved-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-saved-cards-api-openapi.yml
- filename: accept-blue-surcharge-api-openapi.yml
  format: yaml
  label: accept.blue Surcharge API
  slug: accept-blue-surcharge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-surcharge-api-openapi.yml
- filename: accept-blue-transactions-api-openapi.yml
  format: yaml
  label: accept.blue Transactions API
  slug: accept-blue-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-transactions-api-openapi.yml
- filename: accept-blue-webhooks-api-openapi.yml
  format: yaml
  label: accept.blue Webhooks API
  slug: accept-blue-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accept-blue/openapi/accept-blue-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: accept.blue Authentication
name_suffix: Authentication
oauth_flows: []
overview: accept.blue secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: accept.blue
provider_slug: accept-blue
scheme_count: 1
schemes:
- description: '<a href="https://en.wikipedia.org/wiki/Basic_access_authentication" target="_blank">Basic authentication</a>

    is a simple authentication scheme built into the HTTP protocol.

    The client sends each HTTP request with an `Authorization` header that contains the word `Basic`,

    followed by a space and a base64-encoded string with the username and password (if applicable) joined by a colon (i.e. `username:'
  name: BasicAuthentication
  scheme: basic
  sources:
  - openapi/accept-blue-api-v2-openapi.yml
  - openapi/accept-blue-iso-api-v1-openapi.yml
  type: http
slug: accept-blue-authentication
source_filename: accept-blue-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/accept-blue-api-v2-openapi.yml, openapi/accept-blue-iso-api-v1-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BasicAuthentication\n  type: http\n  scheme: basic\n  description: |-\n    <a href=\"https://en.wikipedia.org/wiki/Basic_access_authentication\" target=\"_blank\">Basic authentication</a>\n    is a simple authentication scheme built into the HTTP protocol.\n    The client sends each HTTP request with an `Authorization` header that contains the word `Basic`,\n    followed by a space and a base64-encoded string with the username and password (if applicable) joined by a colon (i.e. `username:\n  sources:\n  - openapi/accept-blue-api-v2-openapi.yml\n  - openapi/accept-blue-iso-api-v1-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/accept-blue/authentication/accept-blue-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Payments
- Payment Gateway
- Credit Cards
- ACH
- Tokenization
- Recurring Billing
- Invoicing
- Webhooks
---
