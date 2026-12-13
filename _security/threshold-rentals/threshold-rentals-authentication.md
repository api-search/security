---
anonymous_access: false
api_key_in: []
api_specs:
- filename: threshold-rentals-bookings-api-openapi.yml
  format: yaml
  label: Threshold Rentals Bookings API
  slug: threshold-rentals-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threshold-rentals/openapi/threshold-rentals-bookings-api-openapi.yml
- filename: threshold-rentals-quotes-api-openapi.yml
  format: yaml
  label: Threshold Rentals Quotes API
  slug: threshold-rentals-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threshold-rentals/openapi/threshold-rentals-quotes-api-openapi.yml
- filename: threshold-rentals-search-api-openapi.yml
  format: yaml
  label: Threshold Rentals Search API
  slug: threshold-rentals-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threshold-rentals/openapi/threshold-rentals-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Threshold Rentals Authentication
name_suffix: Authentication
oauth_flows: []
overview: Threshold Rentals secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Threshold Rentals
provider_slug: threshold-rentals
scheme_count: 1
schemes:
- description: Any stable token of 8+ characters identifying your agent. Bookings are visible only to the token that made them.
  name: agentToken
  scheme: bearer
  sources:
  - openapi/threshold-rentals-openapi.json
  type: http
slug: threshold-rentals-authentication
source_filename: threshold-rentals-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/threshold-rentals-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: agentToken\n  type: http\n  scheme: bearer\n  description: Any stable token of 8+ characters identifying your agent. Bookings are visible\n    only to the token that made them.\n  sources:\n  - openapi/threshold-rentals-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/threshold-rentals/authentication/threshold-rentals-authentication.yml
summary_line: http · 1 scheme
tags:
- Vacation Rentals
- AI Assistant
- Direct Booking
- Host Tools
- Independent Hosts
---
