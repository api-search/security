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
name: PitchBoost Authentication
name_suffix: Authentication
oauth_flows: []
overview: PitchBoost secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PitchBoost
provider_slug: pitchboost-ai
scheme_count: 1
schemes:
- description: PitchBoost API key (pb_live_...).
  name: apiKey
  scheme: bearer
  sources:
  - openapi/pitchboost-ai-openapi.json
  type: http
slug: pitchboost-ai-authentication
source_filename: pitchboost-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pitchboost-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: PitchBoost API key (pb_live_...).\n  sources:\n  - openapi/pitchboost-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pitchboost-ai/authentication/pitchboost-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Presentation
- Deck Builder
- Software-as-a-Service
- Oregon
---
