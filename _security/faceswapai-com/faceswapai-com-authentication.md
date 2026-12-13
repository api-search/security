---
anonymous_access: false
api_key_in: []
api_specs:
- filename: faceswapai-com-face-swap-api-openapi.yml
  format: yaml
  label: FaceSwapAI Face swap API
  slug: faceswapai-com-face-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faceswapai-com/openapi/faceswapai-com-face-swap-api-openapi.yml
- filename: faceswapai-com-tasks-api-openapi.yml
  format: yaml
  label: FaceSwapAI Tasks API
  slug: faceswapai-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faceswapai-com/openapi/faceswapai-com-tasks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FaceSwapAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: FaceSwapAI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FaceSwapAI
provider_slug: faceswapai-com
scheme_count: 1
schemes:
- bearerFormat: FaceSwapAI API key
  description: 'Create a key in the FaceSwapAI API key manager. Keep it on your server and send it as Authorization: Bearer YOUR_API_KEY.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/faceswapai-com-openapi.json
  type: http
slug: faceswapai-com-authentication
source_filename: faceswapai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/faceswapai-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: FaceSwapAI API key\n  description: 'Create a key in the FaceSwapAI API key manager. Keep it on your server and send\n    it as Authorization: Bearer YOUR_API_KEY.'\n  sources:\n  - openapi/faceswapai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/faceswapai-com/authentication/faceswapai-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Face Swap
- Image Processing
- Video Processing
---
