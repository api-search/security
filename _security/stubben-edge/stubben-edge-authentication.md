---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stubben-edge-credit-notes-api-openapi.yml
  format: yaml
  label: Stubben Edge Credit Notes API
  slug: stubben-edge-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-credit-notes-api-openapi.yml
- filename: stubben-edge-entities-api-openapi.yml
  format: yaml
  label: Stubben Edge Entities API
  slug: stubben-edge-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-entities-api-openapi.yml
- filename: stubben-edge-entity-bank-accounts-api-openapi.yml
  format: yaml
  label: Stubben Edge Entity Bank Accounts API
  slug: stubben-edge-entity-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-entity-bank-accounts-api-openapi.yml
- filename: stubben-edge-finance-document-generator-api-api-openapi.yml
  format: yaml
  label: Stubben Edge Finance Document Generator API
  slug: stubben-edge-finance-document-generator-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-finance-document-generator-api-api-openapi.yml
- filename: stubben-edge-health-api-openapi.yml
  format: yaml
  label: Stubben Edge Health API
  slug: stubben-edge-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-health-api-openapi.yml
- filename: stubben-edge-invoices-api-openapi.yml
  format: yaml
  label: Stubben Edge Invoices API
  slug: stubben-edge-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-invoices-api-openapi.yml
- filename: stubben-edge-statements-api-openapi.yml
  format: yaml
  label: Stubben Edge Statements API
  slug: stubben-edge-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-statements-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Stubben Edge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stubben Edge secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Stubben Edge
provider_slug: stubben-edge
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/finance-document-generator.openapi.json
  - openapi/stubben-edge-openapi.json
  type: http
slug: stubben-edge-authentication
source_filename: stubben-edge-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/finance-document-generator.openapi.json, openapi/stubben-edge-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/finance-document-generator.openapi.json\n  - openapi/stubben-edge-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stubben-edge/authentication/stubben-edge-authentication.yml
summary_line: http · 1 scheme
tags:
- Marketplace
- Insurance
- Savings
- Investment
- Brokerage
- Financial Services
---
