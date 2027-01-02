---
anonymous_access: false
api_key_in: []
api_specs:
- filename: feedkeeping-com-brands-api-openapi.yml
  format: yaml
  label: Feedkeeping Brands API
  slug: feedkeeping-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeping-com/openapi/feedkeeping-com-brands-api-openapi.yml
- filename: feedkeeping-com-posts-api-openapi.yml
  format: yaml
  label: Feedkeeping Posts API
  slug: feedkeeping-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeping-com/openapi/feedkeeping-com-posts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Feedkeeping Authentication
name_suffix: Authentication
oauth_flows: []
overview: Feedkeeping secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Feedkeeping
provider_slug: feedkeeping-com
scheme_count: 1
schemes:
- description: 'Create an API key in the dashboard under API keys, then send ''Authorization: Bearer <key>''.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/feedkeeping-com-openapi.json
  type: http
slug: feedkeeping-com-authentication
source_filename: feedkeeping-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/feedkeeping-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Create an API key in the dashboard under API keys, then send ''Authorization:\n    Bearer <key>''.'\n  sources:\n  - openapi/feedkeeping-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/feedkeeping-com/authentication/feedkeeping-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media
- Publishing
- Marketing
- Automation
---
