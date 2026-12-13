---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: ZoningVerdict Authentication
name_suffix: Authentication
oauth_flows: []
overview: ZoningVerdict secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ZoningVerdict
provider_slug: zoningverdict-com
scheme_count: 3
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/zoningverdict-com-openapi.json
  type: http
- in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/zoningverdict-com-openapi.json
  type: apiKey
- in: header
  name: x402
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/zoningverdict-com-openapi.json
  type: apiKey
slug: zoningverdict-com-authentication
source_filename: zoningverdict-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zoningverdict-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/zoningverdict-com-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/zoningverdict-com-openapi.json\n- name: x402\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  sources:\n  - openapi/zoningverdict-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zoningverdict-com/authentication/zoningverdict-com-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Zoning
- Real Estate
- Planning
- Data
---
