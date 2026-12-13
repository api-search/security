---
anonymous_access: false
api_key_in: []
api_specs:
- filename: polaralabs-com-openapi.yml
  format: yaml
  label: Polara Labs API
  slug: polara-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polaralabs-com/openapi/polaralabs-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Polara Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Polara Labs secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Polara Labs
provider_slug: polaralabs-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/polaralabs-com-openapi.yml
  type: http
slug: polaralabs-com-authentication
source_filename: polaralabs-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/polaralabs-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/polaralabs-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/polaralabs-com/authentication/polaralabs-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Compliance
- SOC 2
- ISO 27001
- GRC
- Security
- Audit
---
