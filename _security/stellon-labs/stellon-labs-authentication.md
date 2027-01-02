---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stellon-labs-models-api-openapi.yml
  format: yaml
  label: Stellon Labs Models API
  slug: stellon-labs-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellon-labs/openapi/stellon-labs-models-api-openapi.yml
- filename: stellon-labs-realtime-api-openapi.yml
  format: yaml
  label: Stellon Labs Realtime API
  slug: stellon-labs-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellon-labs/openapi/stellon-labs-realtime-api-openapi.yml
- filename: stellon-labs-speech-to-text-api-openapi.yml
  format: yaml
  label: Stellon Labs Speech to text API
  slug: stellon-labs-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellon-labs/openapi/stellon-labs-speech-to-text-api-openapi.yml
- filename: stellon-labs-text-to-speech-api-openapi.yml
  format: yaml
  label: Stellon Labs Text to speech API
  slug: stellon-labs-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellon-labs/openapi/stellon-labs-text-to-speech-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Stellon Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stellon Labs secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Stellon Labs
provider_slug: stellon-labs
scheme_count: 1
schemes:
- bearerFormat: KittenML API key
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/stellon-labs-openapi.yml
  type: http
slug: stellon-labs-authentication
source_filename: stellon-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/stellon-labs-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: KittenML API key\n  sources:\n  - openapi/stellon-labs-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stellon-labs/authentication/stellon-labs-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Text-to-Speech
- Speech-to-Text
- Voice
- Voice Cloning
- Edge AI
- Machine Learning
- Real-Time
- Open Weights
---
