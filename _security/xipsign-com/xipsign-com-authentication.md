---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xipsign-com-openapi.yml
  format: yaml
  label: XipSign API
  slug: xipsign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipsign-com/openapi/xipsign-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: XipSign Authentication
name_suffix: Authentication
oauth_flows: []
overview: XipSign secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: XipSign
provider_slug: xipsign-com
scheme_count: 1
schemes:
- description: An API key of one org and the environment its prefix names.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/xipsign-com-openapi.yml
  type: http
slug: xipsign-com-authentication
source_filename: xipsign-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/xipsign-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key of one org and the environment its prefix names.\n  sources:\n  - openapi/xipsign-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/xipsign-com/authentication/xipsign-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- E-Signature
- Documents
- Envelopes
- Webhook
---
