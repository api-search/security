---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smsvertpro-com-openapi.yml
  format: yaml
  label: SMS Vert Pro API
  slug: sms-vert-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SMS Vert Pro Authentication
name_suffix: Authentication
oauth_flows: []
overview: SMS Vert Pro secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SMS Vert Pro
provider_slug: smsvertpro-com
scheme_count: 1
schemes:
- description: Token d'API obtenu avec `generate_token` (64 caractères).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/smsvertpro-com-openapi.yml
  type: http
slug: smsvertpro-com-authentication
source_filename: smsvertpro-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/smsvertpro-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Token d'API obtenu avec `generate_token` (64 caractères).\n  sources:\n  - openapi/smsvertpro-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/smsvertpro-com/authentication/smsvertpro-com-authentication.yml
summary_line: http · 1 scheme
tags:
- SMS
- Marketing
- Messaging
- France
- MCP
- OTP
- RCS
- Transactional Messaging
---
