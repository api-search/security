---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: footballoddsapi-com-openapi.yml
  format: yaml
  label: Football Odds API
  slug: football-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/footballoddsapi-com/openapi/footballoddsapi-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FootballOddsAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: FootballOddsAPI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FootballOddsAPI
provider_slug: footballoddsapi-com
scheme_count: 1
schemes:
- description: Made at https://footballoddsapi.com/account. `demo` is free.
  in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/footballoddsapi-com-openapi.yml
  type: apiKey
slug: footballoddsapi-com-authentication
source_filename: footballoddsapi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/footballoddsapi-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Made at https://footballoddsapi.com/account. `demo` is free.\n  sources:\n  - openapi/footballoddsapi-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/footballoddsapi-com/authentication/footballoddsapi-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Sports
- Odds
- Data
- Football
---
