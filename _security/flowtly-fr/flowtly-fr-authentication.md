---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: flowtly-fr-openapi.yml
  format: yaml
  label: Flowtly API
  slug: flowtly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowtly-fr/openapi/flowtly-fr-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Flowtly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flowtly secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Flowtly
provider_slug: flowtly-fr
scheme_count: 2
schemes:
- description: Value for the Authorization header parameter.
  in: header
  name: apiKey
  parameter: Authorization
  sources:
  - openapi/flowtly-fr-openapi.yml
  type: apiKey
- bearerFormat: JWT
  name: JWT
  scheme: bearer
  sources:
  - openapi/flowtly-fr-openapi.yml
  type: http
slug: flowtly-fr-authentication
source_filename: flowtly-fr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/flowtly-fr-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Value for the Authorization header parameter.\n  sources:\n  - openapi/flowtly-fr-openapi.yml\n- name: JWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/flowtly-fr-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/flowtly-fr/authentication/flowtly-fr-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- ERP
- Invoicing
- Human Resources
- Time Tracking
- Project Management
- CRM
- MCP
---
