---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: highland-electric-transportation-openapi.json
  format: json
  label: Highland Fleets API
  slug: highland-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highland-electric-transportation/openapi/highland-electric-transportation-openapi.json
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Highland Electric Authentication
name_suffix: Authentication
oauth_flows: []
overview: Highland Electric secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Highland Electric
provider_slug: highland-electric-transportation
scheme_count: 1
schemes:
- description: 'Enter the Bearer Authorization string as following: `Bearer my-jwt`'
  in: header
  name: Bearer
  parameter: Authorization
  sources:
  - openapi/highland-electric-transportation-openapi.json
  type: apiKey
slug: highland-electric-transportation-authentication
source_filename: highland-electric-transportation-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/highland-electric-transportation-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Enter the Bearer Authorization string as following: `Bearer my-jwt`'\n  sources:\n  - openapi/highland-electric-transportation-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/highland-electric-transportation/authentication/highland-electric-transportation-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Fleet Electrification
- Electric School Buses
- Vehicle-to-Grid
- Municipal Fleets
- Electrification-as-a-Service
- Charging Infrastructure
---
