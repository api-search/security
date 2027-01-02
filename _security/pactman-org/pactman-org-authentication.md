---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pactman-org-openapi.yml
  format: yaml
  label: Nonprofit Check Plus API
  slug: nonprofit-check-plus
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactman-org/openapi/pactman-org-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pactman Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pactman secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pactman
provider_slug: pactman-org
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: JWT token for the NonprofitCheck API
  name: Nonprofit Check JWT
  scheme: bearer
  sources:
  - openapi/pactman-org-openapi.yml
  type: http
slug: pactman-org-authentication
source_filename: pactman-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/pactman-org-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: Nonprofit Check JWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: JWT token for the NonprofitCheck API\n  sources:\n  - openapi/pactman-org-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pactman-org/authentication/pactman-org-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Non-Profit
- Verification
- Compliance
- Nonprofit Data
- IRS
- OFAC
- MCP
---
