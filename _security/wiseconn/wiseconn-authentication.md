---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wiseconn-alarms-api-openapi.yml
  format: yaml
  label: WiseConn Alarms API
  slug: wiseconn-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-alarms-api-openapi.yml
- filename: wiseconn-alerts-api-openapi.yml
  format: yaml
  label: WiseConn Alerts API
  slug: wiseconn-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-alerts-api-openapi.yml
- filename: wiseconn-data-api-openapi.yml
  format: yaml
  label: WiseConn Data API
  slug: wiseconn-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-data-api-openapi.yml
- filename: wiseconn-dga-api-openapi.yml
  format: yaml
  label: WiseConn DGA API
  slug: wiseconn-dga-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-dga-api-openapi.yml
- filename: wiseconn-farms-api-openapi.yml
  format: yaml
  label: WiseConn Farms API
  slug: wiseconn-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-farms-api-openapi.yml
- filename: wiseconn-flushing-api-openapi.yml
  format: yaml
  label: WiseConn Flushing API
  slug: wiseconn-flushing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-flushing-api-openapi.yml
- filename: wiseconn-hydraulics-api-openapi.yml
  format: yaml
  label: WiseConn Hydraulics API
  slug: wiseconn-hydraulics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-hydraulics-api-openapi.yml
- filename: wiseconn-irrigations-api-openapi.yml
  format: yaml
  label: WiseConn Irrigations API
  slug: wiseconn-irrigations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-irrigations-api-openapi.yml
- filename: wiseconn-measures-api-openapi.yml
  format: yaml
  label: WiseConn Measures API
  slug: wiseconn-measures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-measures-api-openapi.yml
- filename: wiseconn-nodes-api-openapi.yml
  format: yaml
  label: WiseConn Nodes API
  slug: wiseconn-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-nodes-api-openapi.yml
- filename: wiseconn-pump-systems-api-openapi.yml
  format: yaml
  label: WiseConn Pump Systems API
  slug: wiseconn-pump-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-pump-systems-api-openapi.yml
- filename: wiseconn-stations-api-openapi.yml
  format: yaml
  label: WiseConn Stations API
  slug: wiseconn-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-stations-api-openapi.yml
- filename: wiseconn-zones-api-openapi.yml
  format: yaml
  label: WiseConn Zones API
  slug: wiseconn-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-zones-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WiseConn Authentication
name_suffix: Authentication
oauth_flows: []
overview: WiseConn secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WiseConn
provider_slug: wiseconn
scheme_count: 1
schemes:
- description: This apiKey is provided from Wiseconn Support
  in: header
  name: apiKey
  parameter: api_key
  sources:
  - openapi/wiseconn-open-data-openapi.yml
  - openapi/wiseconn-openapi.yml
  type: apiKey
slug: wiseconn-authentication
source_filename: wiseconn-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/wiseconn-open-data-openapi.yml, openapi/wiseconn-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: api_key\n  description: This apiKey is provided from Wiseconn Support\n  sources:\n  - openapi/wiseconn-open-data-openapi.yml\n  - openapi/wiseconn-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/wiseconn/authentication/wiseconn-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Agriculture
- Irrigation
- IoT
- Water Management
- Precision Agriculture
---
