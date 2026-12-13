---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: roledawn-com-apps-api-openapi.yml
  format: yaml
  label: RoleDawn Apps API
  slug: roledawn-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-apps-api-openapi.yml
- filename: roledawn-com-jobs-api-openapi.yml
  format: yaml
  label: RoleDawn Jobs API
  slug: roledawn-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-jobs-api-openapi.yml
- filename: roledawn-com-signals-api-openapi.yml
  format: yaml
  label: RoleDawn Signals API
  slug: roledawn-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roledawn-com/openapi/roledawn-com-signals-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RoleDawn Authentication
name_suffix: Authentication
oauth_flows: []
overview: RoleDawn secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RoleDawn
provider_slug: roledawn-com
scheme_count: 1
schemes:
- description: 'Optional free personal key from https://roledawn.com/api/key (email only). Moves the daily count from your IP to your key: 50 requests per key per UTC day. Applies to the Hiring Signals API only.'
  in: header
  name: RoleDawnKey
  parameter: X-RoleDawn-Key
  sources:
  - openapi/roledawn-com-jobs-openapi.json
  - openapi/roledawn-com-signals-openapi.json
  type: apiKey
slug: roledawn-com-authentication
source_filename: roledawn-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/roledawn-com-jobs-openapi.json, openapi/roledawn-com-signals-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: RoleDawnKey\n  type: apiKey\n  in: header\n  parameter: X-RoleDawn-Key\n  description: 'Optional free personal key from https://roledawn.com/api/key (email only). Moves\n    the daily count from your IP to your key: 50 requests per key per UTC day. Applies to the\n    Hiring Signals API only.'\n  sources:\n  - openapi/roledawn-com-jobs-openapi.json\n  - openapi/roledawn-com-signals-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/roledawn-com/authentication/roledawn-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Hiring signals
- B2B Sales
---
