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
name: Bmgmoney Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bmgmoney secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Bmgmoney
provider_slug: bmgmoney
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/bmgmoney-openapi.json
  type: http
slug: bmgmoney-authentication
source_filename: bmgmoney-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/bmgmoney-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/bmgmoney-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/bmgmoney/authentication/bmgmoney-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- Loans
- Employee Benefits
- Financial Wellness
- Retirement
---
