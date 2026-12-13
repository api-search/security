---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vuela Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vuela secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vuela
provider_slug: vuela-ai
scheme_count: 1
schemes:
- description: API token generated in the Vuela dashboard.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/vuela-ai-openapi.json
  type: http
slug: vuela-ai-authentication
source_filename: vuela-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vuela-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API token generated in the Vuela dashboard.\n  sources:\n  - openapi/vuela-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vuela-ai/authentication/vuela-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Marketing
- Content Generation
- Video
- Image
- Audio
---
