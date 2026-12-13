---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vitef-com-b2b-v1-api-openapi.yml
  format: yaml
  label: Vitef B2B (v1) API
  slug: vitef-com-b2b-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitef-com/openapi/vitef-com-b2b-v1-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vitef Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vitef secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vitef
provider_slug: vitef-com
scheme_count: 1
schemes:
- description: 'Clé d’API Vitef : `vf_live_…` (production) ou `vf_test_…` (simulation).'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/vitef-com-openapi.json
  type: http
slug: vitef-com-authentication
source_filename: vitef-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vitef-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Clé d’API Vitef : `vf_live_…` (production) ou `vf_test_…` (simulation).'\n  sources:\n  - openapi/vitef-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vitef-com/authentication/vitef-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
