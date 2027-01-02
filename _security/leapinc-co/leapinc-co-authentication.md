---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leapinc-co-openapi.json
  format: json
  label: Leap Public API
  slug: leap-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapinc-co/openapi/leapinc-co-openapi.json
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Leap Inc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leap Inc secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Leap Inc
provider_slug: leapinc-co
scheme_count: 1
schemes:
- name: HTTPBasic
  scheme: basic
  sources:
  - openapi/leapinc-co-openapi.json
  type: http
slug: leapinc-co-authentication
source_filename: leapinc-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: derived\nsource: openapi/leapinc-co-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBasic\n  type: http\n  scheme: basic\n  sources:\n  - openapi/leapinc-co-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/leapinc-co/authentication/leapinc-co-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Retail
- Platform
- Omnichannel
- Inventory
---
