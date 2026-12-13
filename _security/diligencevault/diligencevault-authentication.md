---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: diligencevault-firms-api-openapi.yml
  format: yaml
  label: DiligenceVault Firms API
  slug: diligencevault-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diligencevault/openapi/diligencevault-firms-api-openapi.yml
- filename: diligencevault-get-token-api-openapi.yml
  format: yaml
  label: DiligenceVault Get Token API
  slug: diligencevault-get-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diligencevault/openapi/diligencevault-get-token-api-openapi.yml
- filename: diligencevault-products-download-api-openapi.yml
  format: yaml
  label: DiligenceVault Products Download API
  slug: diligencevault-products-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diligencevault/openapi/diligencevault-products-download-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: DiligenceVault Authentication
name_suffix: Authentication
oauth_flows: []
overview: DiligenceVault secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: DiligenceVault
provider_slug: diligencevault
scheme_count: 2
schemes:
- description: To get a new JSON Web Token (JWT) and for every API request
  in: header
  name: ApiKey
  parameter: X-API-KEY
  sources:
  - openapi/diligencevault-openapi.json
  type: apiKey
- bearerFormat: JWT
  description: 'You can create a JSON Web Token (JWT) via our [Get JWT resource](http://dev-dv-portal.azurewebsites.net/api/v1/get-token/).

    Usage format: `Bearer <JWT>`'
  name: JWT
  scheme: bearer
  sources:
  - openapi/diligencevault-openapi.json
  type: http
slug: diligencevault-authentication
source_filename: diligencevault-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: derived\nsource: openapi/diligencevault-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: To get a new JSON Web Token (JWT) and for every API request\n  sources:\n  - openapi/diligencevault-openapi.json\n- name: JWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: |-\n    You can create a JSON Web Token (JWT) via our [Get JWT resource](http://dev-dv-portal.azurewebsites.net/api/v1/get-token/).\n    Usage format: `Bearer <JWT>`\n  sources:\n  - openapi/diligencevault-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/diligencevault/authentication/diligencevault-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Fintech
- Due Diligence
- Investment
- Artificial Intelligence
---
