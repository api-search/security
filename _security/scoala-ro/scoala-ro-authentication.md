---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scoala-ro-client-api-openapi.yml
  format: yaml
  label: SuperȘcoala Client API
  slug: scoala-ro-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoala-ro/openapi/scoala-ro-client-api-openapi.yml
- filename: scoala-ro-public-api-openapi.yml
  format: yaml
  label: SuperȘcoala Public API
  slug: scoala-ro-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoala-ro/openapi/scoala-ro-public-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SuperȘcoala Authentication
name_suffix: Authentication
oauth_flows: []
overview: SuperȘcoala secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SuperȘcoala
provider_slug: scoala-ro
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Opțional. Fără token răspunsurile conțin doar conținutul public.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/scoala-ro-openapi.json
  type: http
slug: scoala-ro-authentication
source_filename: scoala-ro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/scoala-ro-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Opțional. Fără token răspunsurile conțin doar conținutul public.\n  sources:\n  - openapi/scoala-ro-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scoala-ro/authentication/scoala-ro-authentication.yml
summary_line: http · 1 scheme
tags:
- Education
- Platform
- Romania
- Video Lessons
- Interactive
---
