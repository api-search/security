---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dev-match-xyz-hiring-api-openapi.yml
  format: yaml
  label: Shapers Hiring API
  slug: dev-match-xyz-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dev-match-xyz/openapi/dev-match-xyz-hiring-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Shapers Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shapers secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Shapers
provider_slug: dev-match-xyz
scheme_count: 1
schemes:
- description: HTTP 402 challenge when a payment header is required. The rail is off unless enabled.
  name: x402
  scheme: x402
  sources:
  - openapi/dev-match-xyz-openapi.yml
  type: http
slug: dev-match-xyz-authentication
source_filename: dev-match-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/dev-match-xyz-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: x402\n  type: http\n  scheme: x402\n  description: HTTP 402 challenge when a payment header is required. The rail is off unless\n    enabled.\n  sources:\n  - openapi/dev-match-xyz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/dev-match-xyz/authentication/dev-match-xyz-authentication.yml
summary_line: http · 1 scheme
tags:
- Engineering
- Hiring
- Deep Tech
- Artificial Intelligence
- Platform
---
