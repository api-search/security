---
anonymous_access: false
api_key_in: []
api_specs:
- filename: travelino-com-openapi.yml
  format: yaml
  label: Travelino API
  slug: travelino-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelino-com/openapi/travelino-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Travelino Authentication
name_suffix: Authentication
oauth_flows: []
overview: Travelino secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Travelino
provider_slug: travelino-com
scheme_count: 1
schemes:
- description: API key, e.g. tvk_…
  name: bearer
  scheme: bearer
  sources:
  - openapi/travelino-com-openapi.yml
  type: http
slug: travelino-com-authentication
source_filename: travelino-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: searched\nsource: https://travelino.com/developers/\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: API key, e.g. tvk_…\n  sources:\n  - openapi/travelino-com-openapi.yml\ndocs: https://travelino.com/developers/\nkey_prefix: tvk_\nalt_header: X-Api-Key\nkey_scopes:\n- full\n- read\nmax_active_keys: 10\nexpiry: Keys never expire on their own.\nteam_header: Travelino-Account\n"
source_yaml_url: https://artifacts.apis.io/travelino-com/authentication/travelino-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Travel
- Vacation Rentals
- Hospitality
- Booking
- Marketplace
- Property Management
---
