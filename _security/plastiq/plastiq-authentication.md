---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plastiq-billers-api-openapi.yml
  format: yaml
  label: Plastiq Billers API
  slug: plastiq-billers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-billers-api-openapi.yml
- filename: plastiq-categories-api-openapi.yml
  format: yaml
  label: Plastiq Categories API
  slug: plastiq-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-categories-api-openapi.yml
- filename: plastiq-clientsecrets-api-openapi.yml
  format: yaml
  label: Plastiq Client Secrets API
  slug: plastiq-clientsecrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-clientsecrets-api-openapi.yml
- filename: plastiq-documents-api-openapi.yml
  format: yaml
  label: Plastiq Documents API
  slug: plastiq-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-documents-api-openapi.yml
- filename: plastiq-payers-api-openapi.yml
  format: yaml
  label: Plastiq Payers API
  slug: plastiq-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-payers-api-openapi.yml
- filename: plastiq-payment-methods-api-openapi.yml
  format: yaml
  label: Plastiq Payment Methods API
  slug: plastiq-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-payment-methods-api-openapi.yml
- filename: plastiq-payments-api-openapi.yml
  format: yaml
  label: Plastiq Payments API
  slug: plastiq-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-payments-api-openapi.yml
- filename: plastiq-recipients-api-openapi.yml
  format: yaml
  label: Plastiq Recipients API
  slug: plastiq-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-recipients-api-openapi.yml
- filename: plastiq-webhooks-notifications-api-openapi.yml
  format: yaml
  label: Plastiq Webhooks Notifications API
  slug: plastiq-webhooks-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plastiq/openapi/plastiq-webhooks-notifications-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Plastiq Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plastiq secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Plastiq
provider_slug: plastiq
scheme_count: 1
schemes:
- bearerFormat: token
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/plastiq-public-api-openapi.yml
  type: http
slug: plastiq-authentication
source_filename: plastiq-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/plastiq-public-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: token\n  sources:\n  - openapi/plastiq-public-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/plastiq/authentication/plastiq-authentication.yml
summary_line: http · 1 scheme
tags:
- Payments
- B2B
- Fintech
- Business
---
