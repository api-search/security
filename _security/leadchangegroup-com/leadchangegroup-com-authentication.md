---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: leadchangegroup-com-service-api-openapi.yml
  format: yaml
  label: LeadChange Group Service API
  slug: leadchangegroup-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadchangegroup-com/openapi/leadchangegroup-com-service-api-openapi.yml
- filename: leadchangegroup-com-atlas-api-openapi.yml
  format: yaml
  label: LeadChange Group Atlas API
  slug: leadchangegroup-com-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadchangegroup-com/openapi/leadchangegroup-com-atlas-api-openapi.yml
- filename: leadchangegroup-com-datasets-api-openapi.yml
  format: yaml
  label: LeadChange Group Datasets API
  slug: leadchangegroup-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadchangegroup-com/openapi/leadchangegroup-com-datasets-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: LeadChange Group Authentication
name_suffix: Authentication
oauth_flows: []
overview: LeadChange Group secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: LeadChange Group
provider_slug: leadchangegroup-com
scheme_count: 2
schemes:
- description: 'Authorization: Bearer <key>'
  name: bearer
  scheme: bearer
  sources:
  - openapi/leadchangegroup-com-compliance-data-api-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/leadchangegroup-com-compliance-data-api-openapi.yml
  type: apiKey
slug: leadchangegroup-com-authentication
source_filename: leadchangegroup-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/leadchangegroup-com-compliance-data-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer <key>'\n  sources:\n  - openapi/leadchangegroup-com-compliance-data-api-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/leadchangegroup-com-compliance-data-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/leadchangegroup-com/authentication/leadchangegroup-com-authentication.yml
summary_line: apiKey/http · header apiKey · 2 schemes
tags:
- Company
- US Compliance
- Payroll
- Minimum Wage
- Data API
---
