---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sofia-post-com-openapi.yml
  format: yaml
  label: Sofia API
  slug: sofia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofia-post-com/openapi/sofia-post-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sofia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sofia secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sofia
provider_slug: sofia-post-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearer
  scheme: bearer
  sources:
  - openapi/sofia-post-com-openapi.yml
  type: http
slug: sofia-post-com-authentication
source_filename: sofia-post-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/sofia-post-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/sofia-post-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sofia-post-com/authentication/sofia-post-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media
- Publishing
- Scheduling
- Marketing
- Webhook
- MCP
- Small Business
---
