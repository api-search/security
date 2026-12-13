---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: inforcer-assessments-api-openapi.yml
  format: yaml
  label: Inforcer Assessments API
  slug: inforcer-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-assessments-api-openapi.yml
- filename: inforcer-audit-api-openapi.yml
  format: yaml
  label: Inforcer Audit API
  slug: inforcer-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-audit-api-openapi.yml
- filename: inforcer-reports-api-openapi.yml
  format: yaml
  label: Inforcer Reports API
  slug: inforcer-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-reports-api-openapi.yml
- filename: inforcer-tenants-api-openapi.yml
  format: yaml
  label: Inforcer Tenants API
  slug: inforcer-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-tenants-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Inforcer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Inforcer secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Inforcer
provider_slug: inforcer
scheme_count: 1
schemes:
- description: The API key for authentication.
  in: header
  name: apiKeyAuth
  parameter: Inf-Api-Key
  sources:
  - openapi/inforcer-openapi.json
  type: apiKey
slug: inforcer-authentication
source_filename: inforcer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/inforcer-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Inf-Api-Key\n  description: The API key for authentication.\n  sources:\n  - openapi/inforcer-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/inforcer/authentication/inforcer-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- MSP
- Microsoft 365
- Security
- Artificial Intelligence
---
