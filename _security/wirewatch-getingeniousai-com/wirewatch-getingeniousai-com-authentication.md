---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wirewatch-getingeniousai-com-openapi.yml
  format: yaml
  label: WireWatch API
  slug: wirewatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wirewatch-getingeniousai-com/openapi/wirewatch-getingeniousai-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WireWatch (Ingenious AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: WireWatch (Ingenious AI) secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WireWatch (Ingenious AI)
provider_slug: wirewatch-getingeniousai-com
scheme_count: 1
schemes:
- description: API key sent in the X-API-Key header. Keys are issued in the platform dashboard; gated operations return 401 without a valid key.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/wirewatch-getingeniousai-com-openapi.json
  type: apiKey
slug: wirewatch-getingeniousai-com-authentication
source_filename: wirewatch-getingeniousai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/wirewatch-getingeniousai-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key sent in the X-API-Key header. Keys are issued in the platform dashboard;\n    gated operations return 401 without a valid key.\n  sources:\n  - openapi/wirewatch-getingeniousai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wirewatch-getingeniousai-com/authentication/wirewatch-getingeniousai-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Fintech
- Payments
- Fraud Prevention
- Real-Time Monitoring
- Wire Transfers
---
