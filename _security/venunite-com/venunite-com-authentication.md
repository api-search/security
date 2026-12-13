---
anonymous_access: false
api_key_in: []
api_specs:
- filename: venunite-com-events-api-openapi.yml
  format: yaml
  label: VenuNite Events API
  slug: venunite-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venunite-com/openapi/venunite-com-events-api-openapi.yml
- filename: venunite-com-ticket-handoffs-api-openapi.yml
  format: yaml
  label: VenuNite Ticket Handoffs API
  slug: venunite-com-ticket-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venunite-com/openapi/venunite-com-ticket-handoffs-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: VenuNite Authentication
name_suffix: Authentication
oauth_flows: []
overview: VenuNite secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: VenuNite
provider_slug: venunite-com
scheme_count: 1
schemes:
- description: An issued API key, e.g. `vn_live_...`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/venunite-com-openapi.json
  type: http
slug: venunite-com-authentication
source_filename: venunite-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/venunite-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An issued API key, e.g. `vn_live_...`.\n  sources:\n  - openapi/venunite-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/venunite-com/authentication/venunite-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Event
- Data
- US
- Entertainment
---
