---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bujeti-assets-api-openapi.yml
  format: yaml
  label: Bujeti Assets API
  slug: bujeti-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-assets-api-openapi.yml
- filename: bujeti-balances-api-openapi.yml
  format: yaml
  label: Bujeti Balances API
  slug: bujeti-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-balances-api-openapi.yml
- filename: bujeti-beneficiaries-api-openapi.yml
  format: yaml
  label: Bujeti Beneficiaries API
  slug: bujeti-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-beneficiaries-api-openapi.yml
- filename: bujeti-budgets-api-openapi.yml
  format: yaml
  label: Bujeti Budgets API
  slug: bujeti-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-budgets-api-openapi.yml
- filename: bujeti-card-requests-api-openapi.yml
  format: yaml
  label: Bujeti Card Requests API
  slug: bujeti-card-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-card-requests-api-openapi.yml
- filename: bujeti-cards-api-openapi.yml
  format: yaml
  label: Bujeti Cards API
  slug: bujeti-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-cards-api-openapi.yml
- filename: bujeti-categories-api-openapi.yml
  format: yaml
  label: Bujeti Categories API
  slug: bujeti-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-categories-api-openapi.yml
- filename: bujeti-invoices-api-openapi.yml
  format: yaml
  label: Bujeti Invoices API
  slug: bujeti-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-invoices-api-openapi.yml
- filename: bujeti-quotes-api-openapi.yml
  format: yaml
  label: Bujeti Quotes API
  slug: bujeti-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-quotes-api-openapi.yml
- filename: bujeti-requests-api-openapi.yml
  format: yaml
  label: Bujeti Requests API
  slug: bujeti-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-requests-api-openapi.yml
- filename: bujeti-transactions-api-openapi.yml
  format: yaml
  label: Bujeti Transactions API
  slug: bujeti-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-transactions-api-openapi.yml
- filename: bujeti-vendors-api-openapi.yml
  format: yaml
  label: Bujeti Vendors API
  slug: bujeti-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-vendors-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Bujeti Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bujeti secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Bujeti
provider_slug: bujeti
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: 32-char API key. Paying customers only.
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/bujeti-openapi.yaml
  type: http
slug: bujeti-authentication
source_filename: bujeti-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: derived\nsource: openapi/bujeti-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 32-char API key. Paying customers only.\n  sources:\n  - openapi/bujeti-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/bujeti/authentication/bujeti-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Finance
- African Business
- Expense Management
- Corporate Cards
---
