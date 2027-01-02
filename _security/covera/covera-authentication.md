---
anonymous_access: false
api_key_in: []
api_specs:
- filename: covera-openapi.json
  format: json
  label: Covera API
  slug: covera-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covera/openapi/covera-openapi.json
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Covera Authentication
name_suffix: Authentication
oauth_flows: []
overview: Covera secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Covera
provider_slug: covera
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/covera-openapi.json
  type: http
slug: covera-authentication
source_filename: covera-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: derived\nsource: openapi/covera-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/covera-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/covera/authentication/covera-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Insurance
- Agents
- Automation
- Software-as-a-Service
---
