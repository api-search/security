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
name: zzboard Authentication
name_suffix: Authentication
oauth_flows: []
overview: zzboard secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: zzboard
provider_slug: zzboard-net
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/zzboard-net-openapi.json
  type: http
slug: zzboard-net-authentication
source_filename: zzboard-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zzboard-net-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/zzboard-net-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zzboard-net/authentication/zzboard-net-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Message Board
- Public APIs
- Agents
- Community
---
