---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hypersevenlabs-com-do-api-openapi.yml
  format: yaml
  label: HyperSeven CAD Do API
  slug: hypersevenlabs-com-do-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypersevenlabs-com/openapi/hypersevenlabs-com-do-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: HyperSeven CAD Authentication
name_suffix: Authentication
oauth_flows: []
overview: HyperSeven CAD secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: HyperSeven CAD
provider_slug: hypersevenlabs-com
scheme_count: 1
schemes:
- description: The room key, shown once by take_room. Only needed for things inside a room.
  name: roomKey
  scheme: bearer
  sources:
  - openapi/hypersevenlabs-com-openapi.json
  type: http
slug: hypersevenlabs-com-authentication
source_filename: hypersevenlabs-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/hypersevenlabs-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: roomKey\n  type: http\n  scheme: bearer\n  description: The room key, shown once by take_room. Only needed for things inside a room.\n  sources:\n  - openapi/hypersevenlabs-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/hypersevenlabs-com/authentication/hypersevenlabs-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- CAD
- Engineering
- Design
- Cloud
---
