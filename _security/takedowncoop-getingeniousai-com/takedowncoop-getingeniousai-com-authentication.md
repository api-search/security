---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: takedowncoop-getingeniousai-com-openapi.yml
  format: yaml
  label: TakedownCoop API
  slug: takedowncoop-getingeniousai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takedowncoop-getingeniousai-com/openapi/takedowncoop-getingeniousai-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TakedownCoop (Ingenious AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: TakedownCoop (Ingenious AI) secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TakedownCoop (Ingenious AI)
provider_slug: takedowncoop-getingeniousai-com
scheme_count: 1
schemes:
- description: 'API key (tckey_…); Authorization: Bearer <key> is also accepted.'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/takedowncoop-getingeniousai-com-openapi.json
  type: apiKey
slug: takedowncoop-getingeniousai-com-authentication
source_filename: takedowncoop-getingeniousai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: derived\nsource: openapi/takedowncoop-getingeniousai-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'API key (tckey_…); Authorization: Bearer <key> is also accepted.'\n  sources:\n  - openapi/takedowncoop-getingeniousai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/takedowncoop-getingeniousai-com/authentication/takedowncoop-getingeniousai-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Brand Protection
- Takedown Packets
- Small Business
- DNS Monitoring
- Certificate Transparency
---
