---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smarfle-com-account-api-openapi.yml
  format: yaml
  label: Smarfle Account API
  slug: smarfle-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-account-api-openapi.yml
- filename: smarfle-com-customers-api-openapi.yml
  format: yaml
  label: Smarfle Customers API
  slug: smarfle-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-customers-api-openapi.yml
- filename: smarfle-com-invoices-api-openapi.yml
  format: yaml
  label: Smarfle Invoices API
  slug: smarfle-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-invoices-api-openapi.yml
- filename: smarfle-com-jobs-api-openapi.yml
  format: yaml
  label: Smarfle Jobs API
  slug: smarfle-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-jobs-api-openapi.yml
- filename: smarfle-com-services-api-openapi.yml
  format: yaml
  label: Smarfle Services API
  slug: smarfle-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-services-api-openapi.yml
- filename: smarfle-com-webhooks-api-openapi.yml
  format: yaml
  label: Smarfle Webhooks API
  slug: smarfle-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarfle-com/openapi/smarfle-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Smarfle Authentication
name_suffix: Authentication
oauth_flows: []
overview: Smarfle secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Smarfle
provider_slug: smarfle-com
scheme_count: 1
schemes:
- description: 'Authorization: Bearer smk_...'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/smarfle-com-openapi.yml
  type: http
slug: smarfle-com-authentication
source_filename: smarfle-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/smarfle-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer smk_...'\n  sources:\n  - openapi/smarfle-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/smarfle-com/authentication/smarfle-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- CRM
- Field Service Management
- Invoicing
- Scheduling
---
