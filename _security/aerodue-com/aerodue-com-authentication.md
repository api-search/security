---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aerodue-com-openapi.yml
  format: yaml
  label: AeroDue Aviation Intelligence API
  slug: aviation-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerodue-com/openapi/aerodue-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AeroDue Authentication
name_suffix: Authentication
oauth_flows: []
overview: AeroDue secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AeroDue
provider_slug: aerodue-com
scheme_count: 1
schemes:
- description: Use the app key for your approved RapidAPI subscription.
  in: header
  name: RapidApiKey
  parameter: X-RapidAPI-Key
  sources:
  - openapi/aerodue-com-openapi.yml
  type: apiKey
slug: aerodue-com-authentication
source_filename: aerodue-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/aerodue-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: RapidApiKey\n  type: apiKey\n  in: header\n  parameter: X-RapidAPI-Key\n  description: Use the app key for your approved RapidAPI subscription.\n  sources:\n  - openapi/aerodue-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aerodue-com/authentication/aerodue-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Aviation
- Flight Disruptions
- Airports
- Airlines
- Travel
- Passenger Rights
- Weather
---
