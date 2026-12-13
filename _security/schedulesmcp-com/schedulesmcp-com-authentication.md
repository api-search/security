---
anonymous_access: false
api_key_in: []
api_specs:
- filename: schedulesmcp-com-public-api-openapi.yml
  format: yaml
  label: SchedulesMCP Public API
  slug: schedulesmcp-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulesmcp-com/openapi/schedulesmcp-com-public-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SchedulesMCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: SchedulesMCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SchedulesMCP
provider_slug: schedulesmcp-com
scheme_count: 1
schemes:
- description: 'Your API key, sent as `Authorization: Bearer <key>`. Keys are created in the dashboard. A production key is paced at 120 requests per 20 seconds and a test key at 60; beyond the pace, the only limit is the call quota agreed for your account. Each answer with data counts as 1 call; an empty answer is free.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/schedulesmcp-com-openapi.json
  type: http
slug: schedulesmcp-com-authentication
source_filename: schedulesmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/schedulesmcp-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your API key, sent as `Authorization: Bearer <key>`. Keys are created in the\n    dashboard. A production key is paced at 120 requests per 20 seconds and a test key at 60;\n    beyond the pace, the only limit is the call quota agreed for your account. Each answer with\n    data counts as 1 call; an empty answer is free.'\n  sources:\n  - openapi/schedulesmcp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/schedulesmcp-com/authentication/schedulesmcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Ocean Carrier Schedules
- Reliability
---
