---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rivalsweeper-com-account-api-openapi.yml
  format: yaml
  label: RivalSweeper Account API
  slug: rivalsweeper-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-account-api-openapi.yml
- filename: rivalsweeper-com-coverage-api-openapi.yml
  format: yaml
  label: RivalSweeper Coverage API
  slug: rivalsweeper-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-coverage-api-openapi.yml
- filename: rivalsweeper-com-data-request-api-openapi.yml
  format: yaml
  label: RivalSweeper Data Request API
  slug: rivalsweeper-com-data-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-data-request-api-openapi.yml
- filename: rivalsweeper-com-monitoring-api-openapi.yml
  format: yaml
  label: RivalSweeper Monitoring API
  slug: rivalsweeper-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-monitoring-api-openapi.yml
- filename: rivalsweeper-com-signals-api-openapi.yml
  format: yaml
  label: RivalSweeper Signals API
  slug: rivalsweeper-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-signals-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: RivalSweeper Authentication
name_suffix: Authentication
oauth_flows: []
overview: RivalSweeper secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RivalSweeper
provider_slug: rivalsweeper-com
scheme_count: 2
schemes:
- description: Signals API key (rsk_...)
  name: bearer
  scheme: bearer
  sources:
  - openapi/rivalsweeper-com-openapi.json
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/rivalsweeper-com-openapi.json
  type: apiKey
slug: rivalsweeper-com-authentication
source_filename: rivalsweeper-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rivalsweeper-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Signals API key (rsk_...)\n  sources:\n  - openapi/rivalsweeper-com-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/rivalsweeper-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rivalsweeper-com/authentication/rivalsweeper-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- E-Commerce
- Competitive Intelligence
- Artificial Intelligence
- Pricing
- Monitoring
---
