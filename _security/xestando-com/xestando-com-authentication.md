---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xestando-com-accounting-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Accounting V 1 Controller API
  slug: xestando-com-accounting-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-accounting-v-1-controller-api-openapi.yml
- filename: xestando-com-capabilities-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Capabilities V 1 Controller API
  slug: xestando-com-capabilities-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-capabilities-v-1-controller-api-openapi.yml
- filename: xestando-com-documents-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Documents V 1 Controller API
  slug: xestando-com-documents-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-documents-v-1-controller-api-openapi.yml
- filename: xestando-com-expenses-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Expenses V 1 Controller API
  slug: xestando-com-expenses-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-expenses-v-1-controller-api-openapi.yml
- filename: xestando-com-invoices-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Invoices V 1 Controller API
  slug: xestando-com-invoices-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-invoices-v-1-controller-api-openapi.yml
- filename: xestando-com-operations-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Operations V 1 Controller API
  slug: xestando-com-operations-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-operations-v-1-controller-api-openapi.yml
- filename: xestando-com-parties-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Parties V 1 Controller API
  slug: xestando-com-parties-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-parties-v-1-controller-api-openapi.yml
- filename: xestando-com-signatures-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Signatures V 1 Controller API
  slug: xestando-com-signatures-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-signatures-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-invoices-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Invoices V 1 Controller API
  slug: xestando-com-usage-invoices-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-invoices-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-plans-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Plans V 1 Controller API
  slug: xestando-com-usage-plans-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-plans-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-records-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Records V 1 Controller API
  slug: xestando-com-usage-records-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-records-v-1-controller-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Xestando Authentication
name_suffix: Authentication
oauth_flows: []
overview: Xestando secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Xestando
provider_slug: xestando-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Token emitido por https://oauth2.xestando.com
  name: oauth2
  scheme: bearer
  sources:
  - openapi/xestando-com-openapi.json
  type: http
slug: xestando-com-authentication
source_filename: xestando-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/xestando-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: oauth2\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Token emitido por https://oauth2.xestando.com\n  sources:\n  - openapi/xestando-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/xestando-com/authentication/xestando-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Software-as-a-Service
- Business Management
- Invoicing
- Time Tracking
---
