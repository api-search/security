---
anonymous_access: false
api_key_in: []
api_specs:
- filename: backspin-io-openapi.yml
  format: yaml
  label: Backspin Jobs API
  slug: backspin-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backspin-io/openapi/backspin-io-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Backspin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Backspin secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Backspin
provider_slug: backspin-io
scheme_count: 1
schemes:
- description: 'An API key: Authorization: Bearer bsk_live_…'
  name: bearer
  scheme: bearer
  sources:
  - openapi/backspin-io-openapi.yml
  type: http
slug: backspin-io-authentication
source_filename: backspin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/backspin-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'An API key: Authorization: Bearer bsk_live_…'\n  sources:\n  - openapi/backspin-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/backspin-io/authentication/backspin-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Job
- Job Board
- Recruiting
- Job Postings
- Applicant Tracking Systems
- Human Resources
---
