---
anonymous_access: false
api_key_in: []
api_specs:
- filename: remoterocketship-com-openclaw-api-openapi.yml
  format: yaml
  label: Remote Rocketship Openclaw API
  slug: remoterocketship-com-openclaw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoterocketship-com/openapi/remoterocketship-com-openclaw-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Remote Rocketship Authentication
name_suffix: Authentication
oauth_flows: []
overview: Remote Rocketship secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Remote Rocketship
provider_slug: remoterocketship-com
scheme_count: 1
schemes:
- description: API key from your account. This is an opaque key, not a JWT.
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/remoterocketship-com-openapi.json
  type: http
slug: remoterocketship-com-authentication
source_filename: remoterocketship-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/remoterocketship-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: API key from your account. This is an opaque key, not a JWT.\n  sources:\n  - openapi/remoterocketship-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/remoterocketship-com/authentication/remoterocketship-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Remote Jobs
- Job Board
- Aggregator
- Career Search
---
