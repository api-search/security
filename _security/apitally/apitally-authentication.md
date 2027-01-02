---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: apitally-openapi.yml
  format: yaml
  label: Apitally API
  slug: apitally-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitally/openapi/apitally-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Apitally Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apitally secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Apitally
provider_slug: apitally
scheme_count: 1
schemes:
- in: header
  name: APIKeyHeader
  parameter: Api-Key
  sources:
  - openapi/apitally-openapi.yml
  type: apiKey
slug: apitally-authentication
source_filename: apitally-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/apitally-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: Api-Key\n  sources:\n  - openapi/apitally-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/apitally/authentication/apitally-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- API Monitoring
- Analytics
- SDK
- Observability
---
