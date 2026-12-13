---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: bluecargo-bookings-api-openapi.yml
  format: yaml
  label: BlueCargo Bookings API
  slug: bluecargo-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecargo/openapi/bluecargo-bookings-api-openapi.yml
- filename: bluecargo-carriers-api-openapi.yml
  format: yaml
  label: BlueCargo Carriers API
  slug: bluecargo-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecargo/openapi/bluecargo-carriers-api-openapi.yml
- filename: bluecargo-shipments-api-openapi.yml
  format: yaml
  label: BlueCargo Shipments API
  slug: bluecargo-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecargo/openapi/bluecargo-shipments-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: BlueCargo Authentication
name_suffix: Authentication
oauth_flows: []
overview: BlueCargo secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: BlueCargo
provider_slug: bluecargo
scheme_count: 1
schemes:
- in: header
  name: API Key
  parameter: X-Api-Key
  sources:
  - openapi/bluecargo-openapi.json
  type: apiKey
slug: bluecargo-authentication
source_filename: bluecargo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/bluecargo-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: API Key\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/bluecargo-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/bluecargo/authentication/bluecargo-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Freight
- Audit
- Logistics
- Software-as-a-Service
---
