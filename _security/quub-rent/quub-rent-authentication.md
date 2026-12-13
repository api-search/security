---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quub-rent-bookings-api-openapi.yml
  format: yaml
  label: Quub Bookings API
  slug: quub-rent-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-bookings-api-openapi.yml
- filename: quub-rent-guides-api-openapi.yml
  format: yaml
  label: Quub Guides API
  slug: quub-rent-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-guides-api-openapi.yml
- filename: quub-rent-hotels-api-openapi.yml
  format: yaml
  label: Quub Hotels API
  slug: quub-rent-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-hotels-api-openapi.yml
- filename: quub-rent-keys-api-openapi.yml
  format: yaml
  label: Quub Keys API
  slug: quub-rent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-keys-api-openapi.yml
- filename: quub-rent-status-api-openapi.yml
  format: yaml
  label: Quub Status API
  slug: quub-rent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-status-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Quub Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quub secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Quub
provider_slug: quub-rent
scheme_count: 1
schemes:
- description: An optional Quub API key, quub_ and 40 characters. X-API-Key is accepted too.
  name: bearer
  scheme: bearer
  sources:
  - openapi/quub-rent-openapi.json
  type: http
slug: quub-rent-authentication
source_filename: quub-rent-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/quub-rent-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: An optional Quub API key, quub_ and 40 characters. X-API-Key is accepted too.\n  sources:\n  - openapi/quub-rent-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/quub-rent/authentication/quub-rent-authentication.yml
summary_line: http · 1 scheme
tags:
- Hospitality
- Travel
- Booking
- Hotels
- Apartments
---
