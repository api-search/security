---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bwesglobal-com-openapi.yml
  format: yaml
  label: SeaPing Sea Route API
  slug: seaping-sea-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bwesglobal-com/openapi/bwesglobal-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SeaPing Authentication
name_suffix: Authentication
oauth_flows: []
overview: SeaPing secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SeaPing
provider_slug: bwesglobal-com
scheme_count: 1
schemes:
- description: Your SeaPing key, such as `seaping_live_…`. Create one at https://seaping.bwesglobal.com/#keys. Keep live keys on your own server.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/bwesglobal-com-openapi.yml
  type: http
slug: bwesglobal-com-authentication
source_filename: bwesglobal-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/bwesglobal-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: Your SeaPing key, such as `seaping_live_…`. Create one at https://seaping.bwesglobal.com/#keys.\n    Keep live keys on your own server.\n  sources:\n  - openapi/bwesglobal-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/bwesglobal-com/authentication/bwesglobal-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Maritime
- Shipping
- Routing
- Logistics
- Geospatial
- MCP
- Voyage Planning
---
