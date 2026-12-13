---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: bluereacher-com-openapi.yml
  format: yaml
  label: Blue Reacher API
  slug: blue-reacher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluereacher-com/openapi/bluereacher-com-openapi.yml
- filename: bluereacher-com-legacy-openapi.yml
  format: yaml
  label: Blue Reacher Agent API (MCP surface)
  slug: blue-reacher-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluereacher-com/openapi/bluereacher-com-legacy-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Blue Reacher Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blue Reacher secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Blue Reacher
provider_slug: bluereacher-com
scheme_count: 2
schemes:
- description: 'Per-customer API key generated in your Blue Reacher dashboard. Send as: Authorization: Bearer bluereacher_your_api_key'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/bluereacher-com-legacy-openapi.yml
  - openapi/bluereacher-com-openapi.yml
  type: http
- description: The dashboard key from Developers, API Keys. Works on POST /v1/send only.
  in: header
  name: dashboardKey
  parameter: x-custom-location-key
  sources:
  - openapi/bluereacher-com-openapi.yml
  type: apiKey
slug: bluereacher-com-authentication
source_filename: bluereacher-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/bluereacher-com-legacy-openapi.yml, openapi/bluereacher-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Per-customer API key generated in your Blue Reacher dashboard. Send as: Authorization:\n    Bearer bluereacher_your_api_key'\n  sources:\n  - openapi/bluereacher-com-legacy-openapi.yml\n  - openapi/bluereacher-com-openapi.yml\n- name: dashboardKey\n  type: apiKey\n  in: header\n  parameter: x-custom-location-key\n  description: The dashboard key from Developers, API Keys. Works on POST /v1/send only.\n  sources:\n  - openapi/bluereacher-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/bluereacher-com/authentication/bluereacher-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Messaging
- I Message
- SMS
- Sales
- CRM
- MCP
---
