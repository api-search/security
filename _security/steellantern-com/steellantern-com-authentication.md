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
name: Carrier Ledger Authentication
name_suffix: Authentication
oauth_flows: []
overview: Carrier Ledger secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Carrier Ledger
provider_slug: steellantern-com
scheme_count: 1
schemes:
- description: 'From /account/api-keys: a lookup key for carrier, booking and payee checks. Never share a sign-in key.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/steellantern-com-openapi.json
  type: http
slug: steellantern-com-authentication
source_filename: steellantern-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: derived\nsource: openapi/steellantern-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'From /account/api-keys: a lookup key for carrier, booking and payee checks.\n    Never share a sign-in key.'\n  sources:\n  - openapi/steellantern-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/steellantern-com/authentication/steellantern-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Verification
- Ledger
- Compliance
- AI
---
