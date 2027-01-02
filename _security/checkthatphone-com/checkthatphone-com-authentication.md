---
anonymous_access: false
api_key_in: []
api_specs:
- filename: checkthatphone-com-openapi.yml
  format: yaml
  label: CheckThatPhone API
  slug: checkthatphone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkthatphone-com/openapi/checkthatphone-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: CheckThatPhone Authentication
name_suffix: Authentication
oauth_flows: []
overview: CheckThatPhone secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CheckThatPhone
provider_slug: checkthatphone-com
scheme_count: 1
schemes:
- description: Your API key from the CheckThatPhone dashboard.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/checkthatphone-com-openapi.yml
  type: http
slug: checkthatphone-com-authentication
source_filename: checkthatphone-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/checkthatphone-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Your API key from the CheckThatPhone dashboard.\n  sources:\n  - openapi/checkthatphone-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/checkthatphone-com/authentication/checkthatphone-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Phone Validation
- Carrier Lookup
- Line Type
- Telecommunications
- TCPA Compliance
- Do Not Call
---
