---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vnppp-tasks-api-openapi.yml
  format: yaml
  label: Human Relay Tasks API
  slug: vnppp-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vnppp/openapi/vnppp-tasks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Human Relay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Human Relay secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Human Relay
provider_slug: vnppp
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/vnppp-tasks-api-openapi.yml
  type: http
slug: vnppp-authentication
source_filename: vnppp-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/vnppp-tasks-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/vnppp-tasks-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vnppp/authentication/vnppp-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Automation
- Human-in-the-loop
- Task Management
---
