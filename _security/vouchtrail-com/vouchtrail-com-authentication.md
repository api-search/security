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
name: VouchTrail Authentication
name_suffix: Authentication
oauth_flows: []
overview: VouchTrail secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: VouchTrail
provider_slug: vouchtrail-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearer
  scheme: bearer
  sources:
  - openapi/vouchtrail-com-openapi.yml
  type: http
slug: vouchtrail-com-authentication
source_filename: vouchtrail-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vouchtrail-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/vouchtrail-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vouchtrail-com/authentication/vouchtrail-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Trust
- Agents
- Reviews
---
