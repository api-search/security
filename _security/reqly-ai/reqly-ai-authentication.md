---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: reqly-ai-openapi.yml
  format: yaml
  label: Reqly Places API
  slug: reqly-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqly-ai/openapi/reqly-ai-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Reqly Places API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reqly Places API secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Reqly Places API
provider_slug: reqly-ai
scheme_count: 1
schemes:
- in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/reqly-ai-openapi.yml
  type: apiKey
slug: reqly-ai-authentication
source_filename: reqly-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/reqly-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/reqly-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/reqly-ai/authentication/reqly-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Local Business
- Places
- Business Listings
- Geospatial
- Verified Data
- Read Only
---
