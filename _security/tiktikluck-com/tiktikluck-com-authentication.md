---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TikTikLuck Authentication
name_suffix: Authentication
oauth_flows: []
overview: TikTikLuck secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TikTikLuck
provider_slug: tiktikluck-com
scheme_count: 1
schemes:
- description: Your key from Profile → API key (tkl_…)
  name: apiKey
  scheme: bearer
  sources:
  - openapi/tiktikluck-com-openapi.json
  type: http
slug: tiktikluck-com-authentication
source_filename: tiktikluck-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/tiktikluck-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: Your key from Profile → API key (tkl_…)\n  sources:\n  - openapi/tiktikluck-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tiktikluck-com/authentication/tiktikluck-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Gaming
- Platform
- Free
- Browser
- Luck
---
