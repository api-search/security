---
anonymous_access: false
api_key_in: []
api_specs:
- filename: seedaudio-now-audio-api-openapi.yml
  format: yaml
  label: SeedAudio Audio API
  slug: seedaudio-now-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seedaudio-now/openapi/seedaudio-now-audio-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SeedAudio Authentication
name_suffix: Authentication
oauth_flows: []
overview: SeedAudio secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SeedAudio
provider_slug: seedaudio-now
scheme_count: 1
schemes:
- description: An active SeedAudio account API key.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/seedaudio-now-openapi.json
  type: http
slug: seedaudio-now-authentication
source_filename: seedaudio-now-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/seedaudio-now-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: An active SeedAudio account API key.\n  sources:\n  - openapi/seedaudio-now-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/seedaudio-now/authentication/seedaudio-now-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Audio Generation
- Media
- Software-as-a-Service
---
