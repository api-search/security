---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shopsafe-com-au-agent-verification-api-openapi.yml
  format: yaml
  label: ShopSafe Agent verification API
  slug: shopsafe-com-au-agent-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopsafe-com-au/openapi/shopsafe-com-au-agent-verification-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ShopSafe Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShopSafe secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ShopSafe
provider_slug: shopsafe-com-au
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/shopsafe-com-au-openapi.json
  type: http
slug: shopsafe-com-au-authentication
source_filename: shopsafe-com-au-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/shopsafe-com-au-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/shopsafe-com-au-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/shopsafe-com-au/authentication/shopsafe-com-au-authentication.yml
summary_line: http · 1 scheme
tags:
- Brand Protection
- Cybersecurity
- Monitoring
---
