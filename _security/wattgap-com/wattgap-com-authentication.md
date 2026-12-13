---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wattgap-com-energy-api-openapi.yml
  format: yaml
  label: WattGap Energy API
  slug: wattgap-com-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattgap-com/openapi/wattgap-com-energy-api-openapi.yml
- filename: wattgap-com-meta-api-openapi.yml
  format: yaml
  label: WattGap Meta API
  slug: wattgap-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattgap-com/openapi/wattgap-com-meta-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WattGap Authentication
name_suffix: Authentication
oauth_flows: []
overview: WattGap secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WattGap
provider_slug: wattgap-com
scheme_count: 1
schemes:
- in: header
  name: WattGapKey
  parameter: X-WattGap-Key
  sources:
  - openapi/wattgap-com-openapi.json
  type: apiKey
slug: wattgap-com-authentication
source_filename: wattgap-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/wattgap-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: WattGapKey\n  type: apiKey\n  in: header\n  parameter: X-WattGap-Key\n  sources:\n  - openapi/wattgap-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wattgap-com/authentication/wattgap-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Energy
- Homes
- Savings
- Rebate
---
