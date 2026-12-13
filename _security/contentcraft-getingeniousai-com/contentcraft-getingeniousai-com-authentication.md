---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: contentcraft-getingeniousai-com-openapi.yml
  format: yaml
  label: ContentCraft API
  slug: contentcraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contentcraft-getingeniousai-com/openapi/contentcraft-getingeniousai-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ContentCraft AI (Ingenious AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: ContentCraft AI (Ingenious AI) secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ContentCraft AI (Ingenious AI)
provider_slug: contentcraft-getingeniousai-com
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/admt-getingeniousai-com-openapi.json
  - openapi/contentcraft-getingeniousai-com-openapi.json
  type: apiKey
slug: contentcraft-getingeniousai-com-authentication
source_filename: contentcraft-getingeniousai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/admt-getingeniousai-com-openapi.json, openapi/contentcraft-getingeniousai-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/admt-getingeniousai-com-openapi.json\n  - openapi/contentcraft-getingeniousai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/contentcraft-getingeniousai-com/authentication/contentcraft-getingeniousai-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- AI Content Generation
- Keyword Research
- Content Production
- Marketing Tools
- Compliance
- Creator Tools
---
