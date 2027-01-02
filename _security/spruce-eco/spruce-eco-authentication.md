---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spruce-eco-authentication-api-openapi.yml
  format: yaml
  label: Spruce Eco Authentication API
  slug: spruce-eco-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruce-eco/openapi/spruce-eco-authentication-api-openapi.yml
- filename: spruce-eco-estimates-api-openapi.yml
  format: yaml
  label: Spruce Eco Estimates API
  slug: spruce-eco-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruce-eco/openapi/spruce-eco-estimates-api-openapi.yml
- filename: spruce-eco-jobs-api-openapi.yml
  format: yaml
  label: Spruce Eco Jobs API
  slug: spruce-eco-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spruce-eco/openapi/spruce-eco-jobs-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Spruce Eco Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spruce Eco secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Spruce Eco
provider_slug: spruce-eco
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: JWT token obtained from /v1/auth endpoint
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/spruce-eco-openapi.json
  type: http
slug: spruce-eco-authentication
source_filename: spruce-eco-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/spruce-eco-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: JWT token obtained from /v1/auth endpoint\n  sources:\n  - openapi/spruce-eco-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/spruce-eco/authentication/spruce-eco-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Heat Pump
- Solar
- Battery
- Installer
- Renewable Energy
---
