---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pivotbank-app-meta-api-openapi.yml
  format: yaml
  label: PivotBank Meta API
  slug: pivotbank-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pivotbank-app/openapi/pivotbank-app-meta-api-openapi.yml
- filename: pivotbank-app-statements-api-openapi.yml
  format: yaml
  label: PivotBank Statements API
  slug: pivotbank-app-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pivotbank-app/openapi/pivotbank-app-statements-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PivotBank Authentication
name_suffix: Authentication
oauth_flows: []
overview: PivotBank secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PivotBank
provider_slug: pivotbank-app
scheme_count: 1
schemes:
- description: 'An API key, `pvb_live_...`, created at https://pivotbank.app/account/api-keys and shown once. Send it as `Authorization: Bearer pvb_live_...` (an `x-api-key` header is also accepted). Keys belong to a Pro account; a key on any other account is refused with 403.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/pivotbank-app-openapi.json
  type: http
slug: pivotbank-app-authentication
source_filename: pivotbank-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pivotbank-app-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'An API key, `pvb_live_...`, created at https://pivotbank.app/account/api-keys\n    and shown once. Send it as `Authorization: Bearer pvb_live_...` (an `x-api-key` header is\n    also accepted). Keys belong to a Pro account; a key on any other account is refused with\n    403.'\n  sources:\n  - openapi/pivotbank-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pivotbank-app/authentication/pivotbank-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- Banking
- PDF Conversion
- Privacy
---
