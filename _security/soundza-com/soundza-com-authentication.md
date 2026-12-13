---
anonymous_access: false
api_key_in: []
api_specs:
- filename: soundza-com-generations-api-openapi.yml
  format: yaml
  label: Soundza Generations API
  slug: soundza-com-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-generations-api-openapi.yml
- filename: soundza-com-music-api-openapi.yml
  format: yaml
  label: Soundza Music API
  slug: soundza-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-music-api-openapi.yml
- filename: soundza-com-packs-api-openapi.yml
  format: yaml
  label: Soundza Packs API
  slug: soundza-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-packs-api-openapi.yml
- filename: soundza-com-removals-api-openapi.yml
  format: yaml
  label: Soundza Removals API
  slug: soundza-com-removals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-removals-api-openapi.yml
- filename: soundza-com-sounds-api-openapi.yml
  format: yaml
  label: Soundza Sounds API
  slug: soundza-com-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-sounds-api-openapi.yml
- filename: soundza-com-uploads-api-openapi.yml
  format: yaml
  label: Soundza Uploads API
  slug: soundza-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-uploads-api-openapi.yml
- filename: soundza-com-variations-api-openapi.yml
  format: yaml
  label: Soundza Variations API
  slug: soundza-com-variations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-variations-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Soundza Authentication
name_suffix: Authentication
oauth_flows: []
overview: Soundza secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Soundza
provider_slug: soundza-com
scheme_count: 1
schemes:
- description: A Soundza API key, starting sz_live_.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/soundza-com-openapi.json
  type: http
slug: soundza-com-authentication
source_filename: soundza-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/soundza-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A Soundza API key, starting sz_live_.\n  sources:\n  - openapi/soundza-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/soundza-com/authentication/soundza-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Audio
- Free
- Royalty-Free
- Sound Effects
- Music Loops
- Sample Packs
---
