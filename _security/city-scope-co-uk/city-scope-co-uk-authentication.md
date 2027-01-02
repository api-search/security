---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: city-scope-co-uk-data-api-api-openapi.yml
  format: yaml
  label: City Scope Data API Data API
  slug: city-scope-co-uk-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/city-scope-co-uk/openapi/city-scope-co-uk-data-api-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: City Scope Data API Authentication
name_suffix: Authentication
oauth_flows: []
overview: City Scope Data API secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: City Scope Data API
provider_slug: city-scope-co-uk
scheme_count: 2
schemes:
- description: 'Authorization: Bearer cs_live_...'
  name: bearer
  scheme: bearer
  sources:
  - openapi/city-scope-co-uk-openapi.json
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/city-scope-co-uk-openapi.json
  type: apiKey
slug: city-scope-co-uk-authentication
source_filename: city-scope-co-uk-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/city-scope-co-uk-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer cs_live_...'\n  sources:\n  - openapi/city-scope-co-uk-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/city-scope-co-uk-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/city-scope-co-uk/authentication/city-scope-co-uk-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Planning Data
- Property
- PropTech
- Government Data
---
