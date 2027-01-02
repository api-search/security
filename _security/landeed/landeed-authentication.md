---
anonymous_access: false
api_key_in: []
api_specs:
- filename: landeed-openapi.json
  format: json
  label: Landeed Developer API
  slug: landeed-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landeed/openapi/landeed-openapi.json
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Landeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: Landeed secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Landeed
provider_slug: landeed
scheme_count: 1
schemes:
- name: DeveloperApiKey
  scheme: bearer
  sources:
  - openapi/landeed-openapi.json
  type: http
slug: landeed-authentication
source_filename: landeed-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: derived\nsource: openapi/landeed-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: DeveloperApiKey\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/landeed-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/landeed/authentication/landeed-authentication.yml
summary_line: http · 1 scheme
tags:
- Fintech
- PropTech
- Identity
- Real Estate
- India
---
