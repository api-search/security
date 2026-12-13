---
anonymous_access: false
api_key_in: []
api_specs:
- filename: publinio-com-brands-api-openapi.yml
  format: yaml
  label: Publinio Brands API
  slug: publinio-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publinio-com/openapi/publinio-com-brands-api-openapi.yml
- filename: publinio-com-posts-api-openapi.yml
  format: yaml
  label: Publinio Posts API
  slug: publinio-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publinio-com/openapi/publinio-com-posts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Publinio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Publinio secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Publinio
provider_slug: publinio-com
scheme_count: 1
schemes:
- bearerFormat: Publinio API key
  name: publinioKey
  scheme: bearer
  sources:
  - openapi/publinio-com-openapi.json
  type: http
slug: publinio-com-authentication
source_filename: publinio-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/publinio-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: publinioKey\n  type: http\n  scheme: bearer\n  bearerFormat: Publinio API key\n  sources:\n  - openapi/publinio-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/publinio-com/authentication/publinio-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media
- Artificial Intelligence
- Automation
- Analytics
- Integration
---
