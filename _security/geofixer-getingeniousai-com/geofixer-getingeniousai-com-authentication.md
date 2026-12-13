---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: GEOFixer (Ingenious AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: GEOFixer (Ingenious AI) secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: GEOFixer (Ingenious AI)
provider_slug: geofixer-getingeniousai-com
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/geofixer-getingeniousai-com-openapi.yml
  - openapi/geofixer-openapi.json
  type: apiKey
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/geofixer-getingeniousai-com-openapi.yml
  - openapi/geofixer-openapi.json
  type: http
slug: geofixer-getingeniousai-com-authentication
source_filename: geofixer-getingeniousai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/geofixer-getingeniousai-com-openapi.yml, openapi/geofixer-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/geofixer-getingeniousai-com-openapi.yml\n  - openapi/geofixer-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/geofixer-getingeniousai-com-openapi.yml\n  - openapi/geofixer-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/geofixer-getingeniousai-com/authentication/geofixer-getingeniousai-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- AI Citation
- Content Audit
- Local Listing
---
