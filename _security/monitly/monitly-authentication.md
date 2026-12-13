---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: monitly-openapi.yml
  format: yaml
  label: Monitly API
  slug: monitly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monitly/openapi/monitly-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Monitly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monitly secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Monitly
provider_slug: monitly
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/monitly-openapi.yml
  type: apiKey
slug: monitly-authentication
source_filename: monitly-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/monitly-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/monitly-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/monitly/authentication/monitly-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Data
- Statistics
- Dashboards
- Data Platform
- Market Research
---
