---
anonymous_access: false
api_key_in: []
api_specs:
- filename: passtru-openapi.yml
  format: yaml
  label: Passtru Public Developer API
  slug: passtru-public-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passtru/openapi/passtru-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Passtru Authentication
name_suffix: Authentication
oauth_flows: []
overview: Passtru secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Passtru
provider_slug: passtru
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Passtru developer console user session.
  name: developerUser
  scheme: bearer
  sources:
  - openapi/passtru-openapi.yml
  type: http
slug: passtru-authentication
source_filename: passtru-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/passtru-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: developerUser\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Passtru developer console user session.\n  sources:\n  - openapi/passtru-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/passtru/authentication/passtru-authentication.yml
summary_line: http · 1 scheme
tags:
- Identity Verification
- Age Verification
- KYC
- Document Verification
- Sanctions Screening
---
