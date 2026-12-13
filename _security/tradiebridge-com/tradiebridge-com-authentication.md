---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Doovalacky AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Doovalacky AI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Doovalacky AI
provider_slug: tradiebridge-com
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: Authorization
  sources:
  - openapi/tradiebridge-com-openapi.json
  type: apiKey
slug: tradiebridge-com-authentication
source_filename: tradiebridge-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tradiebridge-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/tradiebridge-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tradiebridge-com/authentication/tradiebridge-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Backup
- API Connectors
---
