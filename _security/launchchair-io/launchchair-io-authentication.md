---
anonymous_access: false
api_key_in: []
api_specs:
- filename: launchchair-io-agent-api-openapi.yml
  format: yaml
  label: LaunchChair Agent API
  slug: launchchair-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchchair-io/openapi/launchchair-io-agent-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: LaunchChair Authentication
name_suffix: Authentication
oauth_flows: []
overview: LaunchChair secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: LaunchChair
provider_slug: launchchair-io
scheme_count: 1
schemes:
- bearerFormat: lc_at
  description: Use the full lc_at token from LaunchChair Settings -> API Access.
  name: LaunchChairBearer
  scheme: bearer
  sources:
  - openapi/launchchair-io-openapi.yaml
  type: http
slug: launchchair-io-authentication
source_filename: launchchair-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/launchchair-io-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: LaunchChairBearer\n  type: http\n  scheme: bearer\n  bearerFormat: lc_at\n  description: Use the full lc_at token from LaunchChair Settings -> API Access.\n  sources:\n  - openapi/launchchair-io-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/launchchair-io/authentication/launchchair-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Product-Planning
- MVP
- Founder Tools
- No-Code
---
