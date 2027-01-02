---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stillwind-ai-api-openapi.yml
  format: yaml
  label: Stillwind AI API
  slug: stillwind-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillwind/openapi/stillwind-ai-api-openapi.yml
- filename: stillwind-basic-api-openapi.yml
  format: yaml
  label: Stillwind Basic API
  slug: stillwind-basic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillwind/openapi/stillwind-basic-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Stillwind Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stillwind secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Stillwind
provider_slug: stillwind
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/stillwind-openapi.yml
  type: http
slug: stillwind-authentication
source_filename: stillwind-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/stillwind-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/stillwind-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stillwind/authentication/stillwind-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Electronics
- PCB Design
- Electronic Components
- EDA
- Search
- Artificial Intelligence
---
