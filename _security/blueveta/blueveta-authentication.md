---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blueveta-upright-detection-api-openapi.yml
  format: yaml
  label: Upright Detection API
  slug: upright-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueveta/openapi/blueveta-upright-detection-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: BlueVeta Upright Authentication
name_suffix: Authentication
oauth_flows: []
overview: BlueVeta Upright secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: BlueVeta Upright
provider_slug: blueveta
scheme_count: 1
schemes:
- description: 'Authorization: Bearer bvu_live_... (or bvu_test_... in test mode)'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/blueveta-upright-detection-api-openapi.yml
  type: http
slug: blueveta-authentication
source_filename: blueveta-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/blueveta-upright-detection-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer bvu_live_... (or bvu_test_... in test mode)'\n  sources:\n  - openapi/blueveta-upright-detection-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/blueveta/authentication/blueveta-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Photos
- Orientation
- Artificial Intelligence
- Image Processing
- MCP
- Computer Vision
---
