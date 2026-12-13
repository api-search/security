---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stub-page-pages-api-openapi.yml
  format: yaml
  label: Stub Page Pages API
  slug: stub-page-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stub-page/openapi/stub-page-pages-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Stub Page Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stub Page secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Stub Page
provider_slug: stub-page
scheme_count: 1
schemes:
- description: The edit_key returned by POST /api/pages. Only accepted in the Authorization header — never as a query parameter.
  name: editKey
  scheme: bearer
  sources:
  - openapi/stub-page-openapi.json
  type: http
slug: stub-page-authentication
source_filename: stub-page-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/stub-page-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: editKey\n  type: http\n  scheme: bearer\n  description: The edit_key returned by POST /api/pages. Only accepted in the Authorization\n    header — never as a query parameter.\n  sources:\n  - openapi/stub-page-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stub-page/authentication/stub-page-authentication.yml
summary_line: http · 1 scheme
tags:
- Publishing
- Text
- No-Login
- AI-First
---
