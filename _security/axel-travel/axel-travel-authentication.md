---
anonymous_access: false
api_key_in: []
api_specs:
- filename: axel-travel-account-api-openapi.yml
  format: yaml
  label: Axel Travel Account API
  slug: axel-travel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-account-api-openapi.yml
- filename: axel-travel-flights-api-openapi.yml
  format: yaml
  label: Axel Travel Flights API
  slug: axel-travel-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-flights-api-openapi.yml
- filename: axel-travel-hotels-api-openapi.yml
  format: yaml
  label: Axel Travel Hotels API
  slug: axel-travel-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-hotels-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Axel Travel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Axel Travel secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Axel Travel
provider_slug: axel-travel
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/axel-travel-openapi.json
  type: http
slug: axel-travel-authentication
source_filename: axel-travel-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/axel-travel-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/axel-travel-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/axel-travel/authentication/axel-travel-authentication.yml
summary_line: http · 1 scheme
tags:
- Travel
- Artificial Intelligence
- Booking
- Flights
- Hotels
---
