---
anonymous_access: false
api_key_in: []
api_specs:
- filename: la-suite-authentication-api-openapi.yml
  format: yaml
  label: La Suite Authentication API
  slug: la-suite-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-authentication-api-openapi.yml
- filename: la-suite-items-api-openapi.yml
  format: yaml
  label: La Suite Items API
  slug: la-suite-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-items-api-openapi.yml
- filename: la-suite-metrics-api-openapi.yml
  format: yaml
  label: La Suite Metrics API
  slug: la-suite-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-metrics-api-openapi.yml
- filename: la-suite-rooms-api-openapi.yml
  format: yaml
  label: La Suite Rooms API
  slug: la-suite-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-rooms-api-openapi.yml
- filename: la-suite-users-api-openapi.yml
  format: yaml
  label: La Suite Users API
  slug: la-suite-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-users-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: La Suite Authentication
name_suffix: Authentication
oauth_flows: []
overview: La Suite secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: La Suite
provider_slug: la-suite
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'JWT token obtained from the `/application/token/` endpoint.

    Include in requests as: `Authorization: Bearer <token>`'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/la-suite-visio-openapi.yml
  type: http
slug: la-suite-authentication
source_filename: la-suite-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/la-suite-visio-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: |-\n    JWT token obtained from the `/application/token/` endpoint.\n    Include in requests as: `Authorization: Bearer <token>`\n  sources:\n  - openapi/la-suite-visio-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/la-suite/authentication/la-suite-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Government
- France
- Open Source
- Collaboration
- Video Conferencing
- File Storage
- Productivity
---
