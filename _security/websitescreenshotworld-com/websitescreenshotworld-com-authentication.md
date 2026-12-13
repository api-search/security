---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: websitescreenshotworld-com-instant-snap-api-openapi.yml
  format: yaml
  label: Instant Snap API
  slug: instant-snap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websitescreenshotworld-com/openapi/websitescreenshotworld-com-instant-snap-api-openapi.yml
- filename: websitescreenshotworld-com-auto-schedule-api-openapi.yml
  format: yaml
  label: Auto Schedule API
  slug: auto-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websitescreenshotworld-com/openapi/websitescreenshotworld-com-auto-schedule-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Website Screenshot World Authentication
name_suffix: Authentication
oauth_flows: []
overview: Website Screenshot World secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Website Screenshot World
provider_slug: websitescreenshotworld-com
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/websitescreenshotworld-com-auto-schedule-api-openapi.yml
  - openapi/websitescreenshotworld-com-instant-snap-api-openapi.yml
  type: apiKey
slug: websitescreenshotworld-com-authentication
source_filename: websitescreenshotworld-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/websitescreenshotworld-com-auto-schedule-api-openapi.yml, openapi/websitescreenshotworld-com-instant-snap-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/websitescreenshotworld-com-auto-schedule-api-openapi.yml\n  - openapi/websitescreenshotworld-com-instant-snap-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/websitescreenshotworld-com/authentication/websitescreenshotworld-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Screenshots
- Web Capture
- PDF
- Website Monitoring
- Archiving
- Change Detection
- MCP
---
