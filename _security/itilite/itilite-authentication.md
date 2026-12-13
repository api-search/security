---
anonymous_access: false
api_key_in: []
api_specs:
- filename: itilite-authentication-api-openapi.yml
  format: yaml
  label: Itilite Authentication API
  slug: itilite-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-authentication-api-openapi.yml
- filename: itilite-booking-data-api-openapi.yml
  format: yaml
  label: Itilite Booking Data API
  slug: itilite-booking-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-booking-data-api-openapi.yml
- filename: itilite-itinerary-data-api-openapi.yml
  format: yaml
  label: Itilite Itinerary Data API
  slug: itilite-itinerary-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-itinerary-data-api-openapi.yml
- filename: itilite-user-management-api-openapi.yml
  format: yaml
  label: Itilite User Management API
  slug: itilite-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-user-management-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Itilite Authentication
name_suffix: Authentication
oauth_flows: []
overview: Itilite secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Itilite
provider_slug: itilite
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/itilite-openapi.json
  type: http
slug: itilite-authentication
source_filename: itilite-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/itilite-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/itilite-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/itilite/authentication/itilite-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Travel
- Expenses
- Corporate
- Software-as-a-Service
---
