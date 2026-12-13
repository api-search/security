---
anonymous_access: false
api_key_in: []
api_specs:
- filename: carbone-render-api-openapi.yml
  format: yaml
  label: Carbone Render API
  slug: carbone-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-render-api-openapi.yml
- filename: carbone-status-api-openapi.yml
  format: yaml
  label: Carbone Status API
  slug: carbone-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-status-api-openapi.yml
- filename: carbone-template-api-openapi.yml
  format: yaml
  label: Carbone Template API
  slug: carbone-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-template-api-openapi.yml
- filename: carbone-document-api-openapi.yml
  format: yaml
  label: Carbone Document API
  slug: carbone-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-document-api-openapi.yml
- filename: carbone-convert-api-openapi.yml
  format: yaml
  label: Carbone Convert API
  slug: carbone-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-convert-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Carbone Authentication
name_suffix: Authentication
oauth_flows: []
overview: Carbone secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Carbone
provider_slug: carbone
scheme_count: 1
schemes:
- description: Carbone Cloud API token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/carbone-openapi.yml
  type: http
slug: carbone-authentication
source_filename: carbone-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/carbone-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Carbone Cloud API token\n  sources:\n  - openapi/carbone-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/carbone/authentication/carbone-authentication.yml
summary_line: http · 1 scheme
tags:
- Document Generation
- PDF
- Templates
- Open Source
- Office
- DOCX
- XLSX
---
