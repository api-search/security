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
name: ZenVault Authentication
name_suffix: Authentication
oauth_flows: []
overview: ZenVault secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ZenVault
provider_slug: zenvault-eu
scheme_count: 1
schemes:
- description: Resource management token (zvm_…), returned once when the resource is created
  name: manage
  scheme: bearer
  sources:
  - openapi/zenvault-eu-openapi.json
  type: http
slug: zenvault-eu-authentication
source_filename: zenvault-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zenvault-eu-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: manage\n  type: http\n  scheme: bearer\n  description: Resource management token (zvm_…), returned once when the resource is created\n  sources:\n  - openapi/zenvault-eu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zenvault-eu/authentication/zenvault-eu-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Memory
- Webhook
- Scheduling
- Free
---
