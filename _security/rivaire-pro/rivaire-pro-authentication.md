---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rivaire-pro-account-api-openapi.yml
  format: yaml
  label: Rivaire Account API
  slug: rivaire-pro-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-account-api-openapi.yml
- filename: rivaire-pro-categories-api-openapi.yml
  format: yaml
  label: Rivaire Categories API
  slug: rivaire-pro-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-categories-api-openapi.yml
- filename: rivaire-pro-drafts-api-openapi.yml
  format: yaml
  label: Rivaire Drafts API
  slug: rivaire-pro-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-drafts-api-openapi.yml
- filename: rivaire-pro-insights-api-openapi.yml
  format: yaml
  label: Rivaire Insights API
  slug: rivaire-pro-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-insights-api-openapi.yml
- filename: rivaire-pro-planned-transactions-api-openapi.yml
  format: yaml
  label: Rivaire Planned transactions API
  slug: rivaire-pro-planned-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-planned-transactions-api-openapi.yml
- filename: rivaire-pro-recently-deleted-api-openapi.yml
  format: yaml
  label: Rivaire Recently deleted API
  slug: rivaire-pro-recently-deleted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-recently-deleted-api-openapi.yml
- filename: rivaire-pro-recurring-series-api-openapi.yml
  format: yaml
  label: Rivaire Recurring series API
  slug: rivaire-pro-recurring-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-recurring-series-api-openapi.yml
- filename: rivaire-pro-tags-api-openapi.yml
  format: yaml
  label: Rivaire Tags API
  slug: rivaire-pro-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-tags-api-openapi.yml
- filename: rivaire-pro-transactions-api-openapi.yml
  format: yaml
  label: Rivaire Transactions API
  slug: rivaire-pro-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-transactions-api-openapi.yml
- filename: rivaire-pro-wallets-api-openapi.yml
  format: yaml
  label: Rivaire Wallets API
  slug: rivaire-pro-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-wallets-api-openapi.yml
- filename: rivaire-pro-workspaces-api-openapi.yml
  format: yaml
  label: Rivaire Workspaces API
  slug: rivaire-pro-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivaire-pro/openapi/rivaire-pro-workspaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Rivaire Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rivaire secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rivaire
provider_slug: rivaire-pro
scheme_count: 1
schemes:
- bearerFormat: rvr_...
  name: apiToken
  scheme: bearer
  sources:
  - openapi/rivaire-pro-openapi.json
  type: http
slug: rivaire-pro-authentication
source_filename: rivaire-pro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rivaire-pro-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiToken\n  type: http\n  scheme: bearer\n  bearerFormat: rvr_...\n  sources:\n  - openapi/rivaire-pro-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rivaire-pro/authentication/rivaire-pro-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- Personal Finance
- Budgeting
- Privacy
- Encryption
- Company
---
