---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pestprocrm-com-appointments-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Appointments API
  slug: pestprocrm-com-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-appointments-api-openapi.yml
- filename: pestprocrm-com-customers-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Customers API
  slug: pestprocrm-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-customers-api-openapi.yml
- filename: pestprocrm-com-documentation-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Documentation API
  slug: pestprocrm-com-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-documentation-api-openapi.yml
- filename: pestprocrm-com-equipment-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Equipment API
  slug: pestprocrm-com-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-equipment-api-openapi.yml
- filename: pestprocrm-com-export-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Export API
  slug: pestprocrm-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-export-api-openapi.yml
- filename: pestprocrm-com-invoices-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Invoices API
  slug: pestprocrm-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-invoices-api-openapi.yml
- filename: pestprocrm-com-product-log-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Product Log API
  slug: pestprocrm-com-product-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-product-log-api-openapi.yml
- filename: pestprocrm-com-properties-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Properties API
  slug: pestprocrm-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-properties-api-openapi.yml
- filename: pestprocrm-com-quotes-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Quotes API
  slug: pestprocrm-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-quotes-api-openapi.yml
- filename: pestprocrm-com-reports-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Reports API
  slug: pestprocrm-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-reports-api-openapi.yml
- filename: pestprocrm-com-service-records-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Service Records API
  slug: pestprocrm-com-service-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-service-records-api-openapi.yml
- filename: pestprocrm-com-webhooks-api-openapi.yml
  format: yaml
  label: PestPro Smart CRM Webhooks API
  slug: pestprocrm-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pestprocrm-com/openapi/pestprocrm-com-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: PestPro Smart CRM Authentication
name_suffix: Authentication
oauth_flows: []
overview: PestPro Smart CRM secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PestPro Smart CRM
provider_slug: pestprocrm-com
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: Firebase ID token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pestprocrm-com-openapi.yml
  type: http
- description: API key for programmatic access
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/pestprocrm-com-openapi.yml
  type: apiKey
slug: pestprocrm-com-authentication
source_filename: pestprocrm-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/pestprocrm-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Firebase ID token\n  sources:\n  - openapi/pestprocrm-com-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key for programmatic access\n  sources:\n  - openapi/pestprocrm-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pestprocrm-com/authentication/pestprocrm-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Pest Control
- CRM
- Software-as-a-Service
- Artificial Intelligence
- Small Business
---
