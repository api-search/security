---
anonymous_access: false
api_key_in: []
api_specs:
- filename: videostemporales-net-capabilities-api-openapi.yml
  format: yaml
  label: Videos Temporales Capabilities API
  slug: videostemporales-net-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videostemporales-net/openapi/videostemporales-net-capabilities-api-openapi.yml
- filename: videostemporales-net-upload-api-openapi.yml
  format: yaml
  label: Videos Temporales Upload API
  slug: videostemporales-net-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videostemporales-net/openapi/videostemporales-net-upload-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Videos Temporales Authentication
name_suffix: Authentication
oauth_flows: []
overview: Videos Temporales secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Videos Temporales
provider_slug: videostemporales-net
scheme_count: 1
schemes:
- bearerFormat: VT_AGENT_API_KEY
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/videostemporales-net-openapi.json
  type: http
slug: videostemporales-net-authentication
source_filename: videostemporales-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/videostemporales-net-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: VT_AGENT_API_KEY\n  sources:\n  - openapi/videostemporales-net-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/videostemporales-net/authentication/videostemporales-net-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
