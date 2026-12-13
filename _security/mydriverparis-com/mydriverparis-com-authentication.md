---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: mydriverparis-com-openapi.yml
  format: yaml
  label: MyDriverParis Booking API
  slug: mydriverparis-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydriverparis-com/openapi/mydriverparis-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: MyDriverParis Authentication
name_suffix: Authentication
oauth_flows: []
overview: MyDriverParis secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: MyDriverParis
provider_slug: mydriverparis-com
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/mydriverparis-com-openapi.yml
  type: apiKey
slug: mydriverparis-com-authentication
source_filename: mydriverparis-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/mydriverparis-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/mydriverparis-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/mydriverparis-com/authentication/mydriverparis-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Transportation
- Chauffeur
- Travel
- MCP
- Booking
- Paris
---
