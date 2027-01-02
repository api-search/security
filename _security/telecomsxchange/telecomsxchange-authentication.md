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
name: Telecomsxchange Authentication
name_suffix: Authentication
oauth_flows: []
overview: Telecomsxchange secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Telecomsxchange
provider_slug: telecomsxchange
scheme_count: 1
schemes:
- description: 'Username: your portal login. Password: your API key (Profile & Preferences).'
  name: digestAuth
  scheme: digest
  sources:
  - openapi/telecomsxchange-openapi.json
  type: http
slug: telecomsxchange-authentication
source_filename: telecomsxchange-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/telecomsxchange-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: digestAuth\n  type: http\n  scheme: digest\n  description: 'Username: your portal login. Password: your API key (Profile & Preferences).'\n  sources:\n  - openapi/telecomsxchange-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/telecomsxchange/authentication/telecomsxchange-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
