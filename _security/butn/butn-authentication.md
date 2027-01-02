---
anonymous_access: false
api_key_in: []
api_specs:
- filename: butn-authentication-api-openapi.yml
  format: yaml
  label: Butn Authentication API
  slug: butn-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-authentication-api-openapi.yml
- filename: butn-bank-feed-api-openapi.yml
  format: yaml
  label: Butn Bank Feed API
  slug: butn-bank-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-bank-feed-api-openapi.yml
- filename: butn-debtor-history-summary-api-openapi.yml
  format: yaml
  label: Butn Debtor History Summary API
  slug: butn-debtor-history-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-debtor-history-summary-api-openapi.yml
- filename: butn-end-user-status-callback-webhook-api-openapi.yml
  format: yaml
  label: Butn End User Status - Callback/Webhook API
  slug: butn-end-user-status-callback-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-callback-webhook-api-openapi.yml
- filename: butn-end-user-status-get-api-openapi.yml
  format: yaml
  label: Butn End User Status (GET) API
  slug: butn-end-user-status-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-get-api-openapi.yml
- filename: butn-end-user-status-post-api-openapi.yml
  format: yaml
  label: Butn End User Status (POST) API
  slug: butn-end-user-status-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-post-api-openapi.yml
- filename: butn-payment-schedule-api-openapi.yml
  format: yaml
  label: Butn Payment Schedule API
  slug: butn-payment-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-payment-schedule-api-openapi.yml
- filename: butn-register-and-transact-api-openapi.yml
  format: yaml
  label: Butn Register and Transact API
  slug: butn-register-and-transact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-register-and-transact-api-openapi.yml
- filename: butn-register-api-openapi.yml
  format: yaml
  label: Butn Register API
  slug: butn-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-register-api-openapi.yml
- filename: butn-transaction-api-openapi.yml
  format: yaml
  label: Butn Transaction API
  slug: butn-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-api-openapi.yml
- filename: butn-transaction-reconciled-api-openapi.yml
  format: yaml
  label: Butn Transaction Reconciled API
  slug: butn-transaction-reconciled-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-reconciled-api-openapi.yml
- filename: butn-transaction-status-api-openapi.yml
  format: yaml
  label: Butn Transaction Status API
  slug: butn-transaction-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-status-api-openapi.yml
- filename: butn-transaction-status-callback-webhook-api-openapi.yml
  format: yaml
  label: Butn Transaction Status - Callback/Webhook API
  slug: butn-transaction-status-callback-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-status-callback-webhook-api-openapi.yml
- filename: butn-user-inactive-api-openapi.yml
  format: yaml
  label: Butn User Inactive API
  slug: butn-user-inactive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-user-inactive-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Butn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Butn secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Butn
provider_slug: butn
scheme_count: 1
schemes:
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/butn-api-documentation-api-openapi.yml
  type: http
slug: butn-authentication
source_filename: butn-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/butn-api-documentation-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/butn-api-documentation-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/butn/authentication/butn-authentication.yml
summary_line: http · 1 scheme
tags:
- Payments
- Australia
- Embedded Finance
- Invoice Finance
- Accounts Receivable
- Accounts Payable
- B2B BNPL
- Business Lending
- Cash Flow
- Working Capital
---
