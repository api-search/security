---
anonymous_access: false
api_key_in: []
api_specs:
- filename: elayne-dev-api-openapi.yml
  format: yaml
  label: Elayne Dev API
  slug: elayne-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-dev-api-openapi.yml
- filename: elayne-jobs-api-openapi.yml
  format: yaml
  label: Elayne Jobs API
  slug: elayne-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-jobs-api-openapi.yml
- filename: elayne-system-api-openapi.yml
  format: yaml
  label: Elayne System API
  slug: elayne-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-system-api-openapi.yml
- filename: elayne-webhooks-api-openapi.yml
  format: yaml
  label: Elayne Webhooks API
  slug: elayne-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elayne/openapi/elayne-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Elayne Authentication
name_suffix: Authentication
oauth_flows: []
overview: Elayne secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Elayne
provider_slug: elayne
scheme_count: 1
schemes:
- description: API key passed as Bearer token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/elayne-openapi.yml
  type: http
slug: elayne-authentication
source_filename: elayne-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/elayne-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key passed as Bearer token\n  sources:\n  - openapi/elayne-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/elayne/authentication/elayne-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Estate Settlement
- Probate
- Legal Technology
- Fintech
- Asset Search
- Consumer Services
---
