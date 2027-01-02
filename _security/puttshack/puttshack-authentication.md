---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: puttshack-logging-controller-api-openapi.yml
  format: yaml
  label: Puttshack Logging Controller API
  slug: puttshack-logging-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puttshack/openapi/puttshack-logging-controller-api-openapi.yml
- filename: puttshack-proxy-controller-api-openapi.yml
  format: yaml
  label: Puttshack Proxy Controller API
  slug: puttshack-proxy-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puttshack/openapi/puttshack-proxy-controller-api-openapi.yml
- filename: puttshack-version-api-openapi.yml
  format: yaml
  label: Puttshack Version API
  slug: puttshack-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puttshack/openapi/puttshack-version-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Puttshack Authentication
name_suffix: Authentication
oauth_flows: []
overview: Puttshack secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Puttshack
provider_slug: puttshack
scheme_count: 2
schemes:
- in: header
  name: Puttshack API Key
  parameter: x-ps-api-key
  sources:
  - openapi/puttshack-openapi.json
  type: apiKey
- bearerFormat: JWT
  name: OAuth2 JWT Token
  scheme: bearer
  sources:
  - openapi/puttshack-openapi.json
  type: http
slug: puttshack-authentication
source_filename: puttshack-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: derived\nsource: openapi/puttshack-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: Puttshack API Key\n  type: apiKey\n  in: header\n  parameter: x-ps-api-key\n  sources:\n  - openapi/puttshack-openapi.json\n- name: OAuth2 JWT Token\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/puttshack-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/puttshack/authentication/puttshack-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Mini Golf
- Venue
- Food and Beverage
- Event
- Corporate Events
---
