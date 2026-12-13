---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: highland-electric-fleets-openapi.yml
  format: yaml
  label: Highland Fleets API
  slug: highland-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highland-electric-fleets/openapi/highland-electric-fleets-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Highland Electric Fleets Authentication
name_suffix: Authentication
oauth_flows: []
overview: Highland Electric Fleets secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Highland Electric Fleets
provider_slug: highland-electric-fleets
scheme_count: 1
schemes:
- description: 'Enter the Bearer Authorization string as following: `Bearer my-jwt`'
  in: header
  name: Bearer
  parameter: Authorization
  sources:
  - openapi/highland-electric-fleets-openapi.yml
  type: apiKey
slug: highland-electric-fleets-authentication
source_filename: highland-electric-fleets-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/highland-electric-fleets-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Enter the Bearer Authorization string as following: `Bearer my-jwt`'\n  sources:\n  - openapi/highland-electric-fleets-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/highland-electric-fleets/authentication/highland-electric-fleets-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Electric Vehicles
- Fleet Management
- Education
- Clean Energy
---
