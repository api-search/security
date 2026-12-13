---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pollunit-com-options-api-openapi.yml
  format: yaml
  label: Pollunit Options API
  slug: pollunit-com-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-options-api-openapi.yml
- filename: pollunit-com-polls-api-openapi.yml
  format: yaml
  label: Pollunit Polls API
  slug: pollunit-com-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-polls-api-openapi.yml
- filename: pollunit-com-voters-api-openapi.yml
  format: yaml
  label: Pollunit Voters API
  slug: pollunit-com-voters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-voters-api-openapi.yml
- filename: pollunit-com-votes-api-openapi.yml
  format: yaml
  label: Pollunit Votes API
  slug: pollunit-com-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollunit-com/openapi/pollunit-com-votes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pollunit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pollunit secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pollunit
provider_slug: pollunit-com
scheme_count: 1
schemes:
- bearerFormat: opaque
  description: Personal API token — find yours under My Account → API.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pollunit-com-openapi.json
  - openapi/pollunit-com-openapi.yml
  type: http
slug: pollunit-com-authentication
source_filename: pollunit-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pollunit-com-openapi.json, openapi/pollunit-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: Personal API token — find yours under My Account → API.\n  sources:\n  - openapi/pollunit-com-openapi.json\n  - openapi/pollunit-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pollunit-com/authentication/pollunit-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Polling
- Surveys
- Online Voting
- Software-as-a-Service
- Community
---
