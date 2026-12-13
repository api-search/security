---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tierlistmaps-com-items-api-openapi.yml
  format: yaml
  label: tierlistmaps Items API
  slug: tierlistmaps-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tierlistmaps-com/openapi/tierlistmaps-com-items-api-openapi.yml
- filename: tierlistmaps-com-maps-api-openapi.yml
  format: yaml
  label: tierlistmaps Maps API
  slug: tierlistmaps-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tierlistmaps-com/openapi/tierlistmaps-com-maps-api-openapi.yml
- filename: tierlistmaps-com-presets-api-openapi.yml
  format: yaml
  label: tierlistmaps Presets API
  slug: tierlistmaps-com-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tierlistmaps-com/openapi/tierlistmaps-com-presets-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: tierlistmaps Authentication
name_suffix: Authentication
oauth_flows: []
overview: tierlistmaps secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: tierlistmaps
provider_slug: tierlistmaps-com
scheme_count: 1
schemes:
- description: 'The editToken that create returns. It is the only credential: keep it.'
  name: editToken
  scheme: bearer
  sources:
  - openapi/tierlistmaps-com-openapi.json
  type: http
slug: tierlistmaps-com-authentication
source_filename: tierlistmaps-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: derived\nsource: openapi/tierlistmaps-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: editToken\n  type: http\n  scheme: bearer\n  description: 'The editToken that create returns. It is the only credential: keep it.'\n  sources:\n  - openapi/tierlistmaps-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tierlistmaps-com/authentication/tierlistmaps-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Free
- Tier Lists
- Maps
---
