---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: carteamare-ro-openapi.yml
  format: yaml
  label: CarteaMare API
  slug: carteamare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carteamare-ro/openapi/carteamare-ro-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: CarteaMare Authentication
name_suffix: Authentication
oauth_flows: []
overview: CarteaMare secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CarteaMare
provider_slug: carteamare-ro
scheme_count: 1
schemes:
- description: Free key, format cm_ + 32 characters. Get one at https://carteamare.ro/en/api/key.
  in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/carteamare-ro-openapi.yml
  type: apiKey
slug: carteamare-ro-authentication
source_filename: carteamare-ro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/carteamare-ro-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Free key, format cm_ + 32 characters. Get one at https://carteamare.ro/en/api/key.\n  sources:\n  - openapi/carteamare-ro-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/carteamare-ro/authentication/carteamare-ro-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Company Data
- Romania
- Business Registry
- Financial Statements
- VAT
- Tax
- KYB
- MCP
---
