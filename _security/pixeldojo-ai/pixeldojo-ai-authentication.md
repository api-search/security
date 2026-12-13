---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pixeldojo-ai-openapi.yml
  format: yaml
  label: PixelDojo API
  slug: pixeldojo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixeldojo-ai/openapi/pixeldojo-ai-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PixelDojo Authentication
name_suffix: Authentication
oauth_flows: []
overview: PixelDojo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PixelDojo
provider_slug: pixeldojo-ai
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pixeldojo-ai-openapi.yml
  type: http
slug: pixeldojo-ai-authentication
source_filename: pixeldojo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/pixeldojo-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/pixeldojo-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pixeldojo-ai/authentication/pixeldojo-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Creative Platform
- Subscription
- MCP
- Pay-as-you-go
---
